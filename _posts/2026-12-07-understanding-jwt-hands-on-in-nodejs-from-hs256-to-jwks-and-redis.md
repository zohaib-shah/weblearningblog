---
layout: post
title: "Understanding JWT Hands-On in Node.js: From HS256 to JWKS and Redis"
date: 2026-12-07
categories: [NodeJS]
tags: [nodejs, jwt, jose, redis, security]
author: Zohaib
---

In this guide, we'll learn how JSON Web Tokens (JWTs) really work by running and attacking real code. By the end, you'll have run a small JWT-based system of three services, with key rotation, refresh tokens, Redis-backed revocation, and an attack suite that tries to break it.

## Overview

Most JWT tutorials stop at "sign a token on login, verify it on every request". That works, but it leaves out the questions that come up in a real system: what happens if the secret leaks, how other services get the key, how to log a user out, and what an attacker will try.

We'll go through the [all-about-jwt](https://github.com/zohaib-shah/all-about-jwt) repository, a lab-based course. Each lab answers one of those questions, and the next lab picks up the problem it leaves open:

```
HS256 (one shared secret)
   │  problem: every verifier can also forge tokens
   ▼
RS256/ES256 (private key signs, public key verifies)
   │  problem: how do services get and rotate the public key?
   ▼
JWKS (publish public keys at a URL, identified by kid)
   │  problem: JWTs can't be revoked; refresh tokens need state
   ▼
Redis (denylist, refresh-token store, caches, rate limits)
```

Each lab comes with a markdown guide in the repo root (`01-jwt-fundamentals.md`, `02-symmetric-hs256.md` and so on). This post walks through the labs and shows what each one teaches, with the output they produced when I ran them.

### Prerequisites

The repository was verified with the following versions:

```
node v24.18.0
jose 6.2.13
express 5.3.0
ioredis 6.0.0
Docker 27.4.0 (for Redis)
```

Node.js 20 or newer is required. You also need `curl`, `jq`, and Docker for the Redis sections.

> **Note:** This is educational code with demo credentials (`alice`/`pw`, `orders-secret`, `dev-admin`). The services bind to `127.0.0.1` on purpose. Use the patterns in your own projects, not the code itself.

## Clone and Install the Repository

Let's clone the repository and install its dependencies:

```bash
git clone https://github.com/zohaib-shah/all-about-jwt.git
cd all-about-jwt
npm install
```

The project is written as ES modules (`"type": "module"` in `package.json`) and uses the [`jose`](https://github.com/panva/jose) library for every signing and verification step. The layout looks like this:

```
├── 00-setup.md ... 09-capstone.md   # one guide per lab
├── lab01/ ... lab08/                # small standalone scripts
├── services/
│   ├── auth/                        # issues tokens, serves /.well-known/jwks.json
│   ├── orders/                      # resource service, verifies via JWKS
│   ├── billing/                     # second resource service
│   └── shared/                      # JWKS store, auth middleware, Redis client
├── test/                            # acceptance tests
├── tools/decode.mjs                 # prints a token's header and payload
└── docker-compose.yml               # Redis
```

## Lab 01: The Anatomy of a JWT

A JWT is three base64url-encoded parts joined by dots: `header.payload.signature`. The header says how the token was signed. The payload carries **claims**, which are statements about the user. The signature proves that nobody changed the first two parts.

The `lab01/anatomy.mjs` script signs a token with every standard claim and then splits it apart:

```javascript
const token = await new SignJWT({ role: 'admin' })
  .setProtectedHeader({ alg: 'HS256', typ: 'JWT' })
  .setSubject('user-42')
  .setIssuer('https://auth.local')
  .setAudience('orders-api')
  .setIssuedAt()
  .setExpirationTime('15m')
  .setJti(crypto.randomUUID())
  .sign(key);
```

Run it:

```bash
node lab01/anatomy.mjs
```

The output will look something like this:

```
header : { alg: 'HS256', typ: 'JWT' }
payload: {
  role: 'admin',
  sub: 'user-42',
  iss: 'https://auth.local',
  aud: 'orders-api',
  iat: 1796584977,
  exp: 1796585877,
  jti: 'cea2c858-8dbe-42a9-a04b-60a346f4748f'
}
sig    : QFHSj4MUfq5jiCORWME4ZYvOkUhAwOKOU8zUBrljEqY (32 bytes)
```

The claims `sub` (subject), `iss` (issuer), `aud` (audience), `iat` (issued at), `exp` (expiry) and `jti` (a unique token ID) all show up again in later labs. Note that the payload is only **encoded**, not encrypted. Anyone holding the token can read it, so never put secrets in a JWT.

### Decode is not verify

`lab01/exercises.mjs` shows the most common JWT bug. It changes `role` from `user` to `admin` but keeps the original signature:

```bash
node lab01/exercises.mjs
```

```
1. tampered payload -> rejected: ERR_JWS_SIGNATURE_VERIFICATION_FAILED | signature verification failed
2. expired -> rejected: ERR_JWT_EXPIRED | "exp" claim timestamp check failed
3. token with 2KB claim is 2833 chars (cookies cap ~4KB, sent on every request)
4. decodeJwt on tampered token (no throw!): { role: 'admin', exp: 1796585278 }
```

`jwtVerify` rejects the tampered token, but `decodeJwt` returns `role: 'admin'` without complaint. Decoding only reads the token. If your middleware reads claims before checking the signature, an attacker can grant themselves any role.

## Lab 02: Symmetric Signing with HS256 and How to Break It

HS256 uses one shared secret to both sign and verify. `lab02/server.mjs` is a small Express API with `/login`, `/me` and an admin-only `/admin` route. The important part is the verify call:

```javascript
const { payload } = await jwtVerify(m[1], SECRET, {
  algorithms: ['HS256'], // ALWAYS pin algorithms
  issuer: ISSUER,
  audience: AUDIENCE,
  clockTolerance: 5,
});
```

Pinning `algorithms`, `issuer` and `audience` means the server decides what an acceptable token looks like. The token doesn't get a say. Let's attack the server:

```bash
node lab02/attacks.mjs
```

```
baseline: bob /admin -> 403 (expect 403)
1. tampered role     -> 401 (expect 401)
2. alg=none          -> 401 (expect 401)
4. wrong audience    -> 401 (expect 401)
4b. wrong issuer     -> 401 (expect 401)
control: forged w/ secret -> 200 (expect 200: secret = full compromise)
```

Every attack fails except the last one. That last line is the key lesson of HS256: **anyone who has the secret can forge any token**. The `alg=none` attack sends an unsigned token. Old libraries accepted it, and pinning `algorithms` blocks it.

### Cracking a weak secret

A weak secret can be brute-forced offline from a single captured token. `lab02/crack.mjs` tries a small wordlist:

```bash
node lab02/crack.mjs
```

```
CRACKED secret = "secret" in 0.47 ms
~196,166 guesses/sec on one core
32 random bytes: 2^256 keyspace -> ~1.9e+64 years on this core (infeasible)
```

Always generate HS256 secrets as at least 32 random bytes, for example with `openssl rand -base64 32`. Never use a word you could type.

## Lab 03: Asymmetric Signing with RS256

To avoid a shared secret, asymmetric algorithms sign with a **private key** and verify with a **public key**. A service that holds only the public key can check tokens but can't create them.

Let's generate a key pair, issue a token, and verify it with only the public key:

```bash
mkdir -p lab03/keys
node lab03/generate_keys.mjs
TOKEN=$(node lab03/issuer.mjs)
node lab03/verifier.mjs "$TOKEN"
```

```
Saved private.pem and public.pem
VERIFIED {
  role: 'user',
  sub: 'u1',
  iss: 'https://auth.local',
  aud: 'orders-api',
  exp: 1796585882
}
cannot sign with public key -> CryptoKey instances must be of type "private" for the RS256 algorithm
```

The verifier checks the token fine, and its attempt to mint a token with the public key fails.

### The algorithm confusion attack

`lab03/confusion.mjs` shows a well-known attack. The attacker signs a token with **HS256**, using the server's public key file as the HMAC secret. A verifier that lets the token's `alg` header pick the algorithm will accept the forgery:

```bash
node lab03/confusion.mjs
```

```
GOOD verifier : rejected -> ERR_JOSE_ALG_NOT_ALLOWED
BAD verifier  : ACCEPTED forged admin token -> {
  sub: 'attacker',
  role: 'admin',
  iss: 'https://auth.local',
  aud: 'orders-api',
  exp: 1796585282
}
```

The fix is again `algorithms: ['RS256']`. The repo's `03a-algorithms-explained.md` and `lab03/compare-algs.mjs` go further and compare RS256, PS256, ES256 and EdDSA by token size and speed. The services later in this post use **ES256**, which gives much smaller signatures than RS256.

## Lab 04: Access Tokens, Refresh Tokens and Theft Detection

Short-lived access tokens limit the damage a stolen token can do, but users don't want to log in every few minutes. The usual answer is a pair of tokens:

- **Access token**: a short-lived JWT sent in the `Authorization: Bearer` header.
- **Refresh token**: a long-lived random string, stored in an `httpOnly`, `sameSite: 'strict'` cookie and used only to get a new access token.

`lab04/server.mjs` **rotates** the refresh token every time it's used. Each token belongs to a **family** (one login session). If an already-used token comes back, someone has a copy, so the server revokes the whole family:

```bash
node lab04/theft.mjs
```

```
legit refresh (A->B)      : 200
attacker replays A        : 401 (reuse detected, family revoked)
legit refresh again (B)   : 401 (safe failure: re-login)
```

The legitimate user is logged out too. That's intended: a forced re-login is better than letting an attacker keep a session.

On the client side, `lab04/client.mjs` shows **single-flight refresh**. When five requests hit an expired access token at the same time, only one refresh call goes out:

```
me: alice
5 parallel calls after expiry -> [ 200, 200, 200, 200, 200 ] | refresh calls: 1
```

## Lab 05: Publishing Keys with JWKS and Rotating Them

Once several services verify tokens, copying a public key file to each one doesn't scale. A **JWKS** (JSON Web Key Set) is a JSON document of public keys, usually served at `/.well-known/jwks.json`. Every token carries a `kid` (key ID) in its header that says which key signed it.

In `lab05/keys.mjs`, the `kid` is derived from the key itself:

```javascript
const jwk = await exportJWK(publicKey);
const kid = await calculateJwkThumbprint(jwk); // stable, derived from the key itself
```

Verifiers use `createRemoteJWKSet` from `jose`, which fetches and caches the set:

```javascript
const JWKS = createRemoteJWKSet(new URL('/.well-known/jwks.json', authUrl), { cooldownDuration, cacheMaxAge });
const { payload, protectedHeader } = await jwtVerify(t, JWKS, {
  issuer: authUrl, audience: 'demo-api', algorithms: ['ES256'],
});
```

The rotation drill runs an auth server and a verifier in one process and rotates keys A, B and C:

```bash
node lab05/rotation-drill.mjs
```

```
1. T1 (key A)                                200 kid=tHkAfK…
2. key B published, not active; JWKS keys = 2
3. T1 still ok after B published             200 kid=tHkAfK…
4. T2 (signed by B)                          200 kid=vAZZ4Q…
4. T1 (signed by A) still ok                 200 kid=tHkAfK…
5. T3 (key C) right away (cooldown!)         401 ERR_JWKS_NO_MATCHING_KEY
5b. T3 after cooldown elapsed                200 kid=F54AIh…
6. T1 after key A retired                    401 ERR_JWKS_NO_MATCHING_KEY
6. T2 still fine                             200 kid=vAZZ4Q…
```

Step 5 is the instructive failure. Key C was activated without first being published and waiting for verifiers to fetch it, so the first token signed by C was rejected. The safe order for a rotation is:

1. Publish the new key.
2. Wait at least as long as verifiers cache the JWKS.
3. Start signing with the new key.
4. Retire the old key only after its last token has expired.

## Labs 06 and 07: Microservices and Redis

Now let's put everything together. The `services/` folder contains three Express apps:

- **auth** (`:4000`) logs users in, rotates refresh tokens, signs ES256 access tokens and serves the JWKS.
- **orders** (`:4001`) verifies tokens through the JWKS and calls billing.
- **billing** (`:4002`) is a second resource service.

Redis holds the state that JWTs can't: refresh tokens, revocations, rate limits and a cached copy of the JWKS.

### Start Redis and the services

Make sure Docker is running, then start Redis:

```bash
docker compose up -d redis
docker compose exec redis redis-cli ping
```

The second command should print `PONG`. Next, start the three services in the background:

```bash
npm run auth & npm run orders & npm run billing &
```

### Log in and call the services

Let's log in as `alice` and look at the token:

```bash
TOKEN=$(curl -s -X POST localhost:4000/auth/login \
  -H 'content-type: application/json' \
  -d '{"username":"alice","password":"pw"}' | jq -r .access_token)

node tools/decode.mjs $TOKEN
```

```
header  {
  alg: 'ES256',
  kid: '3OPQXceTglqvjTNobi4Uvp8LrIoRguz63TZMOwH4EWY',
  typ: 'at+jwt'
}
payload {
  scope: 'orders:read orders:write',
  sub: 'alice',
  iss: 'http://localhost:4000',
  aud: 'orders-api',
  iat: 1796585018,
  exp: 1796585318,
  jti: '132d64b1-b338-439d-b892-0322a6c88ba9'
}
```

The token is valid for five minutes and is scoped to one audience, `orders-api`. Let's call orders, and then the route where orders calls billing:

```bash
curl -s localhost:4001/orders -H "authorization: Bearer $TOKEN"
curl -s localhost:4001/orders/1/invoice -H "authorization: Bearer $TOKEN"
```

```
{"user":"alice","orders":[{"id":1},{"id":2}]}
{"caller":"client:orders-svc","order":"1","invoices":[{"id":"inv-1","amount":42}]}
```

The second response says the billing caller is `client:orders-svc`, not `alice`. Alice's token has `aud: 'orders-api'`, so billing would reject it. Orders gets its own token from `/oauth/token` using the **client credentials** grant, as you can see in `services/shared/service-token.mjs`.

Permissions come from the `scope` claim. Bob has only `orders:read`, so creating an order fails with `403`:

```json
{"error":"insufficient_scope","needed":["orders:write"]}
```

### Revoking an access token

A JWT stays valid until it expires. To revoke one early, auth stores its `jti` in a Redis **denylist** for as long as the token has left to live:

```bash
curl -s -X POST localhost:4000/auth/revoke -H "authorization: Bearer $TOKEN"
curl -s -X POST localhost:4001/orders -H "authorization: Bearer $TOKEN" \
  -H 'content-type: application/json' -d '{}'
```

```
{"error":"invalid_token","reason":"revoked"}
```

The denylist check runs only on write routes such as `POST /orders`, so `GET /orders` still works with this token. This is a deliberate trade-off in `services/shared/auth-middleware.mjs`. Read routes keep pure JWT speed, and write routes pay for a Redis lookup. The denylist check **fails closed**: if Redis is down, write routes return `503` instead of accepting a token that may be revoked.

### Why Redis needs atomic operations

`lab07/demo.mjs` shows why the refresh store is written as a Lua script. It sends 20 concurrent requests that all try to use the same refresh token:

```bash
node lab07/demo.mjs
```

```
1. 20 concurrent consumes of one refresh token -> { ok: 1, reuse: 19 } (exactly one "ok")
2. limiter 3/min, 10 parallel calls -> allowed = 3 | ttl = 60
3. sliding window 3 per 400ms: true, true, true, false, false, false, true (true x3, false x3, then true after the window slides)
4. denylist entry ttl = 5 s (disappears with the token)
```

If the store did a separate `GET` and then `DEL`, several racing requests could all succeed. The Lua script in `services/auth/refresh-store.mjs` does both in one step, so exactly one wins. Note also that the store saves only a SHA-256 hash of each refresh token, never the raw value.

## Lab 08: Attack Your Own Services

With the services still running, the attack suite throws eleven forged tokens at the orders service:

```bash
npm run attacks
```

```
attack                                           status result
alg=none                                         401    PASS
HS256 with public JWK x as secret (confusion)    401    PASS
HS256 with JWKS JSON as secret                   401    PASS
foreign key, real kid                            401    PASS
foreign key, jku -> attacker                     401    PASS
foreign key, x5u -> attacker                     401    PASS
foreign key, embedded jwk                        401    PASS
kid path traversal                               401    PASS
kid SQL injection                                401    PASS
garbage token                                    401    PASS
empty signature                                  401    PASS
attacker server contacted by orders?             0      PASS
```

The `jku`, `x5u` and embedded `jwk` attacks are header fields that tell the verifier where to find the key. A careless verifier would fetch the attacker's key and trust it. `services/shared/jwks-store.mjs` loads keys only from the configured JWKS URL and ignores those headers, so the attacker's server was never contacted.

When you're done, stop the services with `kill %1 %2 %3` (or close the terminal) and run `docker compose down`.

## Run the Test Suite

The repo also includes 36 automated tests covering the lab servers, the middleware and an end-to-end acceptance suite. They need Redis running and use database 15:

```bash
docker compose up -d redis
npm test
```

```
ℹ tests 36
ℹ pass 36
ℹ fail 0
```

## Conclusion

In this guide, we've gone through the all-about-jwt repository lab by lab, and we've seen why each layer of a JWT system exists. We've learned how to:

- Read a JWT's header, claims and signature, and why decoding is not verifying
- Sign with HS256, and see how a leaked or weak secret leads to forged tokens
- Use RS256/ES256 key pairs, and block algorithm confusion by pinning `algorithms`
- Rotate refresh tokens and detect stolen ones with token families
- Publish keys through JWKS and rotate them without rejecting valid tokens
- Use Redis for atomic refresh tokens, revocation, rate limits and JWKS caching
- Attack our own services and confirm that every forged token is rejected

Each lab has a matching guide in the repo with exercises and checkpoint questions, and `09-capstone.md` asks you to rebuild the whole system yourself. If you're new to JWT in Express, my earlier post on [simple login and registration with Express.js, Sequelize, bcrypt and JWT](https://www.weblearningblog.com/nodejs/simple-login-and-registration-with-expressjs-sequelize-bcrypt-and-jwt/) is a gentler starting point.
