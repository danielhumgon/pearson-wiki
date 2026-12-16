---
title: "Authentication, Authorization & Security Architecture"
scope: "architecture"
repos: ["pearson-api", "payment-api", "token-tiger-v1", "token-tiger-cli-v1", "tokentiger-collector-spa", "tokentiger-embed-app"]
source_files:
  - "pearson-api/config/passport.js"
  - "pearson-api/src/middleware/validators.js"
  - "pearson-api/src/adapters/jwt.js"
  - "pearson-api/src/adapters/encryption.js"
  - "pearson-api/src/adapters/encryption-data.js"
  - "pearson-api/src/adapters/fullstack.js"
  - "pearson-api/src/use-cases/tos-use-cases.js"
  - "pearson-api/bin/server.js"
  - "payment-api/config/passport.js"
  - "payment-api/src/controllers/rest-api/middleware/validators.js"
  - "payment-api/src/controllers/json-rpc/validators.js"
  - "payment-api/src/controllers/json-rpc/rate-limit.js"
  - "payment-api/src/adapters/token-tiger.js"
  - "token-tiger-v1/src/services/auth.js"
  - "token-tiger-v1/src/components/clickwrap.js"
  - "token-tiger-cli-v1/src/lib/app-utils.js"
  - "token-tiger-cli-v1/src/lib/paths.js"
tags: ["architecture", "auth", "jwt", "passport", "encryption", "security", "tos", "cors", "rate-limit"]
last_verified: "2026-12-16"
---

# Authentication, Authorization & Security Architecture

This document covers every authentication layer, authorization tier, cryptographic mechanism, rate limit, ToS gate, and verified security vulnerability across the 6 repositories.

---

## 1. Authentication Mechanisms Across Services

### 1.1 `pearson-api` User Auth (Passport Local + Bearer JWT)
- **Login (`POST /auth`):** Uses `koa-passport` with `passport-local` (`pearson-api/config/passport.js`), configured with `{ usernameField: 'email', passwordField: 'password' }`. Verifies bcrypt hash via `user.validatePassword()` (`bcryptjs`, salt rounds 10).
- **Token Minting (`user.generateToken()` / `src/adapters/jwt.js`):** Signs `{ id: user._id }` with `jsonwebtoken` using `config.token` and `expiresIn: '24 hours'` (`config.jwtExpiration`).
- **Token Transport:** Clients send `Authorization: Bearer <jwt>`.
- **Session Expiry Check (`GET /auth/expiration`):** Decodes the Bearer JWT via `adapters.jwtLib.getExpiration()` and returns `{ exp, now }`. `token-tiger-v1` logs the user out if `< 1` hour remains (`src/App.js:76`).
- **Account Roles (`User.type`):**
  - `'user'` (default; forced on `POST /users` registration)
  - `'admin'` (required for `ensureAdmin` routes such as `POST /users/credit/add`, `DELETE /projects/:id`, `DELETE /metadatas/:id`, `DELETE /gallery/:id`, `DELETE /chats/:id`, `DELETE /lists/:id`)
  - **Shadow User** (`shadowUser` collection): Cannot authenticate; holds pre-shared NDA payload references until the email registers via `POST /users`, at which point `UserLib.createUser()` migrates payloads and deletes the shadow record.

### 1.2 `pearson-api` Route Middleware (`src/middleware/validators.js`)
Route wrappers in `src/controllers/rest-api/*/index.js` explicitly `await` one of three validator methods (none call `next()`):
1. `ensureUser(ctx)` — Verifies Bearer JWT, loads `User.findById(decoded.id, '-password')` into `ctx.state.user`. Throws `401`.
2. `ensureAdmin(ctx)` — Calls `ensureUser`, additionally asserts `ctx.state.user.type === 'admin'`.
3. `ensureTargetUserOrAdmin(ctx)` — Calls `ensureUser`, additionally asserts `ctx.state.user._id.toString() === ctx.params.id.toString() || ctx.state.user.type === 'admin'`.

### 1.3 `payment-api` Auth & Cross-Service Identity Link
- **User Provisioning:** When a user registers on `pearson-api`, `pearson-api/src/adapters/payment.js` calls `POST ${PAYMENT_API}/users` with `{ email, pearsonId: pearsonUser._id, password: pearsonUser._id }`.
- **Client Dual-Login:** `token-tiger-v1` logs into `pearson-api` first, then automatically logs into `payment-api` (`POST /auth`) using `{ email: pearsonUser.email, password: pearsonUser._id }` — storing separate JWTs in `localStorage['TokenTigerUser']` and `localStorage['TokenTigerUser-payment']`.
- **Token Minting:** `payment-api` signs `{ id: paymentUser._id }` with `payment-api`'s `config.token` with **no expiration claim**.
- **Service-to-Service Admin Auth (`payment-api` → `pearson-api`):** `payment-api/src/adapters/token-tiger.js` logs into `pearson-api` (`POST /auth`) using `PEARSON_AUTH_EMAIL` / `PEARSON_AUTH_PASS` (must be an `'admin'` user on `pearson-api`) at startup and refreshes every **6 hours** via `TimerControllers.renewTokenTigerJWT`.
- **JSON-RPC Auth (`payment-api/src/controllers/json-rpc/validators.js`):** Accepts `params.apiToken` (JWT) inside IPFS private messages for `users/*` endpoints.

### 1.4 Upstream Blockchain Auth (`jwt-bch-lib`)
Both `pearson-api` (`src/adapters/fullstack.js`) and `payment-api` (`src/adapters/fullstack-jwt.js`) use `jwt-bch-lib` to authenticate against `auth.fullstack.cash` (`FULLSTACK_LOGIN` / `FULLSTACK_PASS`) and obtain a FullStack.cash API JWT for `@psf/bch-js` / `minimal-slp-wallet` (when running in `'rest-api'` / `'web2'` interface mode).

### 1.5 Client Token Storage Summary

| Client | Storage Location | Secrets Stored |
|---|---|---|
| `token-tiger-v1` | Browser `localStorage` (`TokenTigerUser`, `TokenTigerUser-payment`) | `pearson-api` JWT, `payment-api` JWT, user object |
| `token-tiger-cli-v1` | `<repo>/user-data/user.json` (git-ignored) | `pearson-api` JWT (`JWT`), `projects`, `user` object |
| `tokentiger-collector-spa` | None in active paths (`localStorage` in dormant `auth.js`) | Public read-only |
| `tokentiger-embed-app` | None | Public read-only |

---

## 2. Terms of Service (ToS) Enforcement

- **Backend (`pearson-api/src/use-cases/tos-use-cases.js`):** Serves current version (`"0.0.1"`) from `termsOfServices/version.json` (`GET /tos/version`) and HTML text from `termsOfServices/content.html` (`GET /tos/content`).
- **Enforcement:** **Client-side only.** `pearson-api` does **not** reject requests from users whose `User.tosVersion` is missing or outdated. `token-tiger-v1` (`components/clickwrap.js`) checks `user.tosVersion !== serverVersion` after login and blocks UI interaction with a modal until the user clicks Accept (`PUT /users/:id` setting `{ user: { tosVersion } }`). CLI users are never prompted.

---

## 3. CORS & Rate Limiting

| Service | CORS Policy | HTTP Rate Limiting | Other Rate Limiting |
|---|---|---|---|
| `pearson-api` | `kcors({ origin: '*', exposeHeaders: ['Content-Disposition'] })` (`bin/server.js:61`) | **None** | Free credits cooldown: 1 credit / 24h (`timeRequeriment`); Bulk API: max 10 items per call (`maxBulkPayload`) |
| `payment-api` | `kcors({ origin: '*' })` (`bin/server.js:86`) | **None** | JSON-RPC over IPFS: **60 req / 1 min** per sender IPFS peer ID (`src/controllers/json-rpc/rate-limit.js`) |

---

## 4. File & Data Encryption (`pearson-api`)

`pearson-api` uses two encryption adapters for private (non-public) payloads:

1. **File Encryption (`src/adapters/encryption.js`):**
   - Algorithm: `aes-256-cbc`
   - Key derivation: `crypto.scryptSync(password, 'salt', 32)` where `password` is derived from the user's/project's `seeds` or mnemonic
   - IV: **Hardcoded static 16-byte string `'abcdefghijklmnop'`** (`encryption.js:52`)
   - Flow: `zip` compresses files → `encryptFile` outputs to `encrypted-files/` → pinned to IPFS/PSFFPP → decrypted on `GET /metadatas/download/:id` or `GET /metadatas/showFiles/:id`
2. **Metadata/Hash Encryption (`src/adapters/encryption-data.js`):**
   - Algorithm: `aes-256-cbc`
   - Key derivation: `MD5(key).toString('hex')` (32-char UTF-8 string)
   - IV: **Hardcoded static `'abcdefghijklmnop'`** (`encryption-data.js:34`)
   - Used to encrypt IPFS hashes written into BCH Memo OP_RETURN transactions (`txId`, `jsonTxId`).

> **Cryptographic Warning:** Reusing a static IV (`'abcdefghijklmnop'`) and static salt (`'salt'`) under AES-256-CBC leaks identical leading plaintext blocks and makes brute-forcing weak keys easier. Do not rely on this scheme for high-sensitivity confidentiality without upgrading to random IVs + AEAD (`aes-256-gcm`).

---

## 5. Consolidated Security Risks & Access-Control Gaps

Every issue below was verified directly in code across `pearson-api`, `payment-api`, and `token-tiger-v1`:

| Severity | Repo | Finding & Exact Location | Impact / Mitigation for New Apps |
|---|---|---|---|
| **Critical** | `pearson-api` | **Wallet secrets exposed in `GET /users` and `GET /users/:id`** (`src/use-cases/user.js:167,181`) | Only `-password` is stripped; any logged-in user receives **every** user's BCH `mnemonic`, `nftSharedCollections[].wif`, and `emailVerificationCode`. Never proxy raw `/users` responses to untrusted contexts. |
| **Critical** | `pearson-api` | **Unauthenticated `POST /macro/replicate`** (`src/controllers/rest-api/macro/index.js:65`) | Router binds controller method directly instead of auth wrapper `this.replicate`, allowing anonymous callers to trigger BCH minting. |
| **Critical** | `pearson-api` & `payment-api` | **Hardcoded JWT signing secret (`config.token`) & fallback keys** (`config/env/*.js`) | Neither `pearson-api` nor `payment-api` reads `config.token` or `config.session` from env vars; both use hardcoded boilerplate strings. Anyone knowing `config.token` can forge an Admin JWT for either service! |
| **Critical** | `pearson-api` & `payment-api` | **Global `NODE_TLS_REJECT_UNAUTHORIZED = '0'`** (`contact/controller.js`, `adapters/contact.js`) | Disables TLS cert verification process-wide (including calls to Stripe, OpenAI, and FullStack.cash). |
| **High** | `payment-api` | **Predictable `payment-api` password (`password = pearsonUser._id`)** (`pearson-api/src/adapters/payment.js`) | Anyone who knows a user's `email` and `pearsonUser._id` (both returned by `GET /users`!) can log into `payment-api` as that user. |
| **High** | `payment-api` | **Missing ownership checks on `/payments` CRUD** (`rest-api/payments/index.js`) | `GET /payments`, `GET /payments/:id`, `PUT /payments/cancel/:id`, `DELETE /payments/:id`, and `POST /payments` only check `ensureUser`, not ownership (only `POST /payments/stripe/verify/:id` verifies owner/admin). |
| **High** | `pearson-api` | **Unauthenticated TUS uploads (`POST/PATCH /files`) & path traversal risk** (`rest-api/files/controller.js`) | No JWT check; `upload_metadata.filename` only replaces whitespace with `-` before `fs.renameSync('files/...')`. |
| **High** | `pearson-api` | **Unauthenticated SSRF on `POST /openai/download`** (`rest-api/openai/index.js:66`) | `ensureUser` is commented out; downloads arbitrary caller-supplied `url`. |
| **High** | `payment-api` | **Plaintext mnemonic logged at startup** (`src/adapters/wallet.adapter.js:73`) | Prints `Wallet mnemonic: ...` to stdout. |
| **Medium** | `pearson-api` | **Weak ownership checks on Projects, Metadatas, Tokens, Galleries** | Most `GET/PUT` routes only check `ensureUser` (authenticated), relying on client UI filtering rather than server-side ACLs. (Exceptions: `POST /token/sort`, `/macro/payload/bulk/*`, and `PUT/DELETE /users/:id` do enforce ownership.) |
| **Medium** | `token-tiger-v1` | **Client-side-only captcha on `/contact`** (`pages/contact.js`) | `POST /contact/us` is public with no server-side captcha verification or rate limit. |
| **Medium** | `pearson-api` & `payment-api` | **Wildcard CORS (`origin: '*'`) & no HTTP rate limiting** | Open to cross-origin requests and brute-force attacks in production. |

---

## Related Pages
- [Ecosystem Overview](./ecosystem-overview.md)
- [`pearson-api` Doc Drift & Quirks](../pearson-api/doc-drift-and-quirks.md)
- [`payment-api` Overview & Quirks](../payment-api/overview-and-architecture.md)
- [Building on `pearson-api` Playbook](../guides/building-on-pearson-api.md)
