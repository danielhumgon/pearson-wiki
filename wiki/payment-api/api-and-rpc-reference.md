---
title: "payment-api: REST API & JSON-RPC Reference"
scope: "payment-api"
repos: ["payment-api"]
source_files:
  - "payment-api/src/controllers/rest-api/index.js"
  - "payment-api/src/controllers/rest-api/middleware/validators.js"
  - "payment-api/src/controllers/rest-api/middleware/error.js"
  - "payment-api/src/controllers/rest-api/auth/index.js"
  - "payment-api/src/controllers/rest-api/auth/controller.js"
  - "payment-api/src/controllers/rest-api/users/index.js"
  - "payment-api/src/controllers/rest-api/users/controller.js"
  - "payment-api/src/controllers/rest-api/payments/index.js"
  - "payment-api/src/controllers/rest-api/payments/controller.js"
  - "payment-api/src/controllers/rest-api/ipfs/index.js"
  - "payment-api/src/controllers/rest-api/ipfs/controller.js"
  - "payment-api/src/controllers/rest-api/contact/index.js"
  - "payment-api/src/controllers/rest-api/contact/controller.js"
  - "payment-api/src/controllers/rest-api/logs/index.js"
  - "payment-api/src/controllers/rest-api/logs/controller.js"
  - "payment-api/src/controllers/json-rpc/index.js"
  - "payment-api/src/controllers/json-rpc/about/index.js"
  - "payment-api/src/controllers/json-rpc/auth/index.js"
  - "payment-api/src/controllers/json-rpc/users/index.js"
  - "payment-api/src/controllers/json-rpc/validators.js"
  - "payment-api/src/controllers/json-rpc/rate-limit.js"
tags: ["payment-api", "rest-api", "json-rpc", "endpoints", "stripe", "bch", "ipfs"]
last_verified: "2026-12-16"
---

# `payment-api`: REST API & JSON-RPC Reference

Base HTTP URL (default): `http://localhost:5020` (production Docker compose maps `5010:5010`).

---

## 1. Auth & Error Conventions

### REST Auth Middleware (`src/controllers/rest-api/middleware/validators.js`)
Expects header `Authorization: Bearer <jwt>` signed with `config.token`.
- **`ensureUser`**: Verifies JWT, loads `User.findById(decoded.id, '-password')` into `ctx.state.user`. Throws `401` on failure.
- **`ensureAdmin`**: Same as `ensureUser`, plus `ctx.state.user.type === 'admin'`.
- **`ensureTargetUserOrAdmin`**: Same as `ensureUser`, plus `ctx.state.user._id.toString() === ctx.params.id.toString()` or `type === 'admin'`.

### Error Format (`src/controllers/rest-api/middleware/error.js`)
Unhandled errors return HTTP `err.status || 500` with plain-text `ctx.body = err.message`. Controller `handleError()` defaults unspecified error statuses to **`422`**.

---

## 2. REST API Route Catalog (20 Endpoints Across 6 Groups)

> Note: When `NO_MONGO` is truthy, `/auth` and `/users` are **not** mounted (`src/controllers/rest-api/index.js:44-52`), while `/payments`, `/ipfs`, `/contact`, and `/logs` remain mounted.

### 2.1 `/auth` (`src/controllers/rest-api/auth/`)

| Method | Path | Auth | Body | Response | Notes |
|---|---|---|---|---|---|
| `POST` | `/auth` | Public | `{ email, password }` | `{ token, user }` (password omitted) | Uses `passport-local` (`usernameField: 'email'`). Returns `401` on invalid credentials. (Apidoc comment erroneously shows `username` instead of `email`.) |

### 2.2 `/users` (`src/controllers/rest-api/users/`)

| Method | Path | Auth | Request | Response | Notes |
|---|---|---|---|---|---|
| `POST` | `/users` | Public | `{ user: { email, password, pearsonId? } }` | `{ user, token }` | Derives next BCH deposit address (`walletIndex`, `walletAddress`). Forces `type: 'user'`. Called by `pearson-api` during signup with `password: pearsonUser._id`. |
| `GET` | `/users` | `ensureUser` | — | `{ users: User[] }` | Returns all users (`-password`). No admin check. |
| `GET` | `/users/:id` | `ensureUser` | Param `id` (`payment-api` `User._id`) | `{ user }` | `404` if not found; `422` on invalid ObjectId. |
| `GET` | `/users/address/:id` | **Public** | Param `id` (**`pearsonId`**) | `{ data: { address, lastPaymentTime, lastReviewTime } }` | Lookup by `pearsonId`. Called by `token-tiger-v1` to show the user's BCH deposit address. `422` if not found. |
| `PUT` | `/users/:id` | `ensureTargetUserOrAdmin` | Param `id`; Body `{ user: { email?, name?, password?, type? } }` | `{ user }` | Changing `type` requires `existingUser.type === 'admin'` (note: checks target user's type rather than caller's type in `use-cases/user.js:126-139`!). |
| `DELETE` | `/users/:id` | `ensureTargetUserOrAdmin` | Param `id` | `{ success: true }` | Deletes user document. |

### 2.3 `/payments` (`src/controllers/rest-api/payments/`)

| Method | Path | Auth | Request | Response | Notes |
|---|---|---|---|---|---|
| `POST` | `/payments` | `ensureUser` | `{ payment: { userId, type, paymentMethod?, stripeUiMode? } }` | `{ payment, checkoutUrl?, clientSecret? }` | `userId` must be `payment-api` `User._id`. `type`: `1` ($2.99 / 3 credits) or `2` ($4.99 / 10 credits). `paymentMethod`: `'Blockchain'` (default) or `'Stripe'`. For Stripe: `stripeUiMode: 'embedded'` returns `clientSecret`; omitted returns `checkoutUrl`. Rejects (`422`) if user already has an `'in-process'` payment. |
| `GET` | `/payments` | `ensureUser` | — | `{ payments: Payment[] }` | Returns **all** payments across all users (no user filter or admin check). |
| `GET` | `/payments/:id` | `ensureUser` | Param `id` (`Payment._id`) | `{ payment }` | `404` if not found; `422` on invalid ObjectId. No ownership check. |
| `PUT` | `/payments/cancel/:id` | `ensureUser` | Param `id` (`Payment._id`) | `{ payment }` | Cancels PaymentIntent or expires Checkout Session if Stripe; sets `status: 'cancelled'`, `completedAt`. No ownership check. |
| `DELETE` | `/payments/:id` | `ensureUser` | Param `id` (`Payment._id`) | `{ success: true }` | Hard-deletes payment document. No ownership check. |
| `POST` | `/payments/stripe/verify/:id` | `ensureUser` + owner/admin | Param `id` (`Payment._id`) | `{ payment }` | Verifies caller is `payment.userId` or `'admin'` (`401` otherwise). Checks Stripe PaymentIntent (`succeeded`) or Checkout Session (`paid`); throws `422` if unpaid. On success, adds credits in `pearson-api` and marks `completed`. Idempotent once `completed`. |

### 2.4 `/ipfs` (`src/controllers/rest-api/ipfs/`)

| Method | Path | Auth | Request | Response | Notes |
|---|---|---|---|---|---|
| `GET` | `/ipfs` | Public | — | `{ status: { ipfsId, multiAddrs, bchAddr, slpAddr, pubKey, peers, relays } }` | Embedded Helia + `helia-coord` status. |
| `POST` | `/ipfs/peers` | Public | `{ showAll?: boolean }` | `{ peers: PeerInfo[] }` | Deduplicated connected peers hydrated with `helia-coord` JSON-LD metadata. |
| `POST` | `/ipfs/relays` | Public | — | `{ relays: { v2Relays, v1Relays } }` | Known circuit relays hydrated with peer names/descriptions. |
| `POST` | `/ipfs/connect` | Public | `{ multiaddr, getDetails? }` | Peer connection result | Connects Helia node to specified multiaddr. |
| `GET` | `/ipfs/node` | Public | — | `{ thisNode }` | Raw `helia-coord` `thisNode` object. |

### 2.5 `/contact` (`src/controllers/rest-api/contact/`)

| Method | Path | Auth | Request | Response | Notes |
|---|---|---|---|---|---|
| `POST` | `/contact/email` | Public | `{ obj: { email, formMessage, emailList? } }` | `{ success: true }` | Sends SMTP email via Nodemailer. Default recipient is `config.emailUser`; overridden if `emailList` array provided. |

### 2.6 `/logs` (`src/controllers/rest-api/logs/`)

| Method | Path | Auth | Request | Response | Notes |
|---|---|---|---|---|---|
| `POST` | `/logs` | Body password (`config.logPass`) | `{ password }` | `{ success: boolean, data?: LogEntry[] \| 'file does not exist' }` | Returns up to 100 newest JSON log lines from today's `logs/koa-<env>-YYYY-MM-DD.log`. Also static HTML viewer mounted at `GET /logs` and generated apidoc at `GET /`. |

---

## 3. JSON-RPC 2.0 over IPFS (`src/controllers/json-rpc/`)

Incoming encrypted private messages delivered by `helia-coord` are parsed with `jsonrpc-lite`, deduplicated via a 30-item in-memory `msgCache` keyed by `payload.id`, routed by `payload.method`, and replied to via `ipfsCoord.useCases.peer.sendPrivateMessage(from, retStr, thisNode)`.

- **Rate Limiting (`src/controllers/json-rpc/rate-limit.js`):** Per sender IPFS peer ID (`from`), default `60` requests per `1` minute (`429` error).
- **Auth (`src/controllers/json-rpc/validators.js`):** Expects `params.apiToken` (JWT) and optional `params.userId` for target checks.

| RPC `method` | `params.endpoint` | Auth | Rate-Limited | Required `params` | Return `result.value` |
|---|---|---|---|---|---|
| `about` | _(none)_ | Public | No | — | `{ success, status: 200, message: JSON.stringify(announceJsonLd), endpoint: 'about' }` |
| `auth` | `authUser` | Public | Yes | `login` (email), `password` | `{ endpoint, userId, userType, userName, userEmail, apiToken, status, success, message }` |
| `users` | `createUser` | Public | Yes | `email`, `password` (`pearsonId?`) | `{ userData, token, endpoint, success, status, message }` |
| `users` | `getAllUsers` | `ensureUser` | Yes | `apiToken` | `{ users, endpoint, success, status, message }` |
| `users` | `getUser` | `ensureUser` | Yes | `apiToken`, `userId` | `{ user, endpoint, success, status, message }` |
| `users` | `updateUser` | `ensureTargetUserOrAdmin` | Yes | `apiToken`, `userId`, fields to update | `{ user, endpoint, success, status, message }` (Bug: if caller is admin, `ensureTargetUserOrAdmin` returns `true` instead of target user doc, breaking `updateUser`/`deleteUser`!) |
| `users` | `deleteUser` | `ensureTargetUserOrAdmin` | Yes | `apiToken`, `userId` | `{ endpoint, success, status, message }` |

> Note: There are **no** JSON-RPC endpoints for `/payments`; payment creation/verification is HTTP REST only.

---

## 4. Ecosystem Integration Points

### 4.1 `pearson-api` → `payment-api`
- `pearson-api/src/adapters/payment.js` calls `POST ${PAYMENT_API}/users` inside `UserLib.createUser()` with:
  ```json
  { "user": { "pearsonId": "<pearsonUser._id>", "email": "<email>", "password": "<pearsonUser._id>" } }
  ```
- Because `payment-api` stores the `pearson-api` user's `_id` as the user's `payment-api` password, `token-tiger-v1` can automatically authenticate the logged-in user against `payment-api` (`POST /auth` with `{ email, password: pearsonUser._id }`) without asking for a second password.

### 4.2 `payment-api` → `pearson-api`
- `POST ${PEARSON_API_URL}/auth` (startup + every 6 hours) with admin credentials (`PEARSON_AUTH_EMAIL`, `PEARSON_AUTH_PASS`).
- `POST ${PEARSON_API_URL}/users/credit/add` with `Authorization: Bearer <adminJwt>` and `{ qty: payment.creditsQuantity, userId: user.pearsonId }` upon BCH sweep or Stripe verification.

### 4.3 `token-tiger-v1` → `payment-api`
See [Endpoint Usage Matrix](../clients/endpoint-usage-matrix.md) and [`token-tiger-v1`](../clients/token-tiger-v1.md) for the full client integration (login/sync, BCH deposit address lookup via `GET /users/address/:pearsonId`, creating/cancelling payments, and embedded Stripe PaymentElement + verification via `POST /payments/stripe/verify/:id`).
