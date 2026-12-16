---
title: "payment-api: Overview, Architecture, Models, and Integrations"
scope: "payment-api"
repos: ["payment-api"]
source_files:
  - "payment-api/package.json"
  - "payment-api/index.js"
  - "payment-api/bin/server.js"
  - "payment-api/config/index.js"
  - "payment-api/config/passport.js"
  - "payment-api/config/env/common.js"
  - "payment-api/config/env/development.js"
  - "payment-api/config/env/production.js"
  - "payment-api/config/env/test.js"
  - "payment-api/src/entities/payment.js"
  - "payment-api/src/entities/user.js"
  - "payment-api/src/adapters/localdb/models/payment.js"
  - "payment-api/src/adapters/localdb/models/users.js"
  - "payment-api/src/adapters/index.js"
  - "payment-api/src/adapters/stripe.js"
  - "payment-api/src/adapters/zmq.js"
  - "payment-api/src/adapters/token-tiger.js"
  - "payment-api/src/adapters/wallet.adapter.js"
  - "payment-api/src/adapters/ipfs/index.js"
  - "payment-api/src/adapters/ipfs/ipfs.js"
  - "payment-api/src/adapters/ipfs/ipfs-coord.js"
  - "payment-api/src/adapters/admin.js"
  - "payment-api/src/adapters/fullstack-jwt.js"
  - "payment-api/src/use-cases/payment.js"
  - "payment-api/src/use-cases/user.js"
  - "payment-api/src/controllers/index.js"
  - "payment-api/src/controllers/timer-controllers.js"
  - "payment-api/util/users/sync-users.js"
  - "payment-api/dev-docs/payment-specs/README.md"
  - "payment-api/dev-docs/payment-specs/payment-processing/README.md"
tags: ["payment-api", "koa", "stripe", "bch", "zmq", "helia", "json-rpc", "mongodb", "credits"]
last_verified: "2026-12-16"
---

# `payment-api`: Overview, Architecture, Models, and Integrations

`payment-api` (package name `ipfs-service-provider` v5.0.0, forked from PSF's `ipfs-service-provider`) is the dedicated billing and credit-top-up microservice for the Token Tiger / Pearson ecosystem. It accepts payments via **Bitcoin Cash (BCH)** (monitored in real time via a full-node ZMQ feed and swept to a treasury address) and **Stripe** (both Hosted Checkout Sessions and Embedded PaymentIntents), then credits user accounts in [`pearson-api`](../pearson-api/overview.md).

It exposes two transport interfaces:
1. **HTTP REST API** via Koa 2 (default port `5020`).
2. **JSON-RPC 2.0 over IPFS/libp2p** via embedded Helia + `helia-coord`.

---

## 1. Runtime & Stack

| Component | Package / Implementation | Notes |
|---|---|---|
| Module System | ES Modules (`"type": "module"`) | Node `^20.16.0` recommended in README |
| HTTP Framework | `koa` 2.13.1, `koa-router` 10, `koa-bodyparser`, `kcors` (`origin: '*'`) | Default port `5020` |
| Database | `mongoose` 5.13.14 (MongoDB) | Models: `user`, `payment` |
| Auth | `koa-passport` (`passport-local`), `bcryptjs`, `jsonwebtoken` | JWT signed with `config.token` |
| Stripe SDK | `stripe` `^17.4.0` | Checkout Sessions + PaymentIntents |
| BCH / Wallet | `minimal-slp-wallet` 5.12.0, `@psf/bch-js`, `jwt-bch-lib` | HD path `m/44'/245'/0'/0/<walletIndex>` |
| Blockchain Feed | `zeromq` (`zeromq/v5-compat.js`), `@psf/bitcoincash-zmq-decoder` | Subscribes to `raw` (`rawtx`, `rawblock`) |
| IPFS / P2P | `helia` 4.2.5, `helia-coord` 1.5.15, `libp2p` 1.9.1 | TCP `4001`, WS `4003`, gossipsub |
| Logging | `winston` + `winston-daily-rotate-file` | Daily logs in `payment-api/logs/koa-<env>-YYYY-MM-DD.log` |
| Testing | `mocha` 10, `chai`, `sinon`, `c8`, `standard` | `npm test` sets `SVC_ENV=test` |

---

## 2. Clean Architecture & Startup Lifecycle

```mermaid
flowchart TB
  Entry["index.js → bin/server.js"] --> Mongo["MongoDB Connect (unless NO_MONGO)"]
  Entry --> Middleware["Koa Middleware: logger, bodyParser, session, error, /docs, /logs, passport, CORS *"]
  Entry --> InitA["controllers.initAdapters()"]
  InitA --> FSJWT["FullStackJWT (if GET_JWT_AT_STARTUP)"]
  InitA --> Wallet["WalletAdapter: default minimal-slp-wallet"]
  InitA --> Helia["IPFSAdapter: Helia + helia-coord (if !test & useIpfs)"]
  InitA --> ZMQ["ZMQ.connect(): tcp://ZMQIP:ZMQPORT"]
  InitA --> TTAuth["TokenTiger.auth(): POST pearson-api/auth (if !test)"]
  Entry --> InitUC["controllers.initUseCases()"]
  Entry --> AttachREST["controllers.attachRESTControllers(app)"]
  Entry --> Listen["app.listen(config.port)"]
  Entry --> SysAdmin["AdminLib.createSystemUser() (unless NO_MONGO)"]
  Entry --> AttachOther["controllers.attachControllers(app) (if !test)"]
  AttachOther --> RPC["JSONRPC router → helia-coord privateLog"]
  AttachOther --> Timers["TimerControllers: 30s reviewPayments, 6h renewTokenTigerJWT"]
```

### Startup Sequence (`payment-api/bin/server.js`)
1. Sets `app.keys = [config.session]` and connects Mongoose unless `NO_MONGO` is truthy (`bin/server.js:48-58`).
2. Registers middleware: `koa-logger`, `koa-bodyparser`, `koa-generic-session`, `errorMiddleware`, static `/docs` at `/`, static `config/logs` at `/logs`, `koa-passport` (`local` strategy authenticating by `email` + `password`), and `kcors({ origin: '*' })` (`bin/server.js:66-86`).
3. Calls `controllers.initAdapters()` (`src/adapters/index.js:45-96`):
   - Optionally fetches a FullStack.cash JWT (`GET_JWT_AT_STARTUP`).
   - Creates a default `minimal-slp-wallet` instance without UTXO initialization.
   - Starts Helia + `helia-coord` unless `SVC_ENV=test` or `DISABLE_IPFS` is set.
   - Connects the ZMQ subscriber socket (`this.zmq.connect()` — note this is **not** awaited and runs even in `test` unless stubbed).
   - Authenticates against `pearson-api` (`this.tokenTiger.auth()`) unless `SVC_ENV=test`.
4. Calls `controllers.initUseCases()` and mounts REST routers (`attachRESTControllers`).
5. Binds HTTP listener on `config.port` (default `5020`).
6. Calls `adminLib.createSystemUser()` (`src/adapters/admin.js:53-119`), which POSTs `system@system.com` with a random 20-char password to `http://localhost:<port>/users` (deleting any prior `system@system.com` on 422), elevates `user.type = 'admin'`, and writes credentials to `config/system-user-<env>.json`.
7. If `config.env !== 'test'`, attaches JSON-RPC controller to `helia-coord` (when `useIpfs`) and starts `TimerControllers` (`bin/server.js:115-117`).
8. Fatal startup errors sleep 5 seconds and call `process.exit(1)` (`bin/server.js:126-135`).

---

## 3. Configuration & Environment Variables

Environment selection (`payment-api/config/index.js:7-16`) reads **`SVC_ENV`** (NOT `KOA_ENV`, despite comments inside `config/env/*.js`):
- `SVC_ENV=development` (default) → `env: 'dev'`, DB `mongodb://localhost:27017/payment-api`
- `SVC_ENV=prod` → `env: 'prod'`, DB `process.env.DBURL || 'mongodb://172.17.0.1:5555/ipfs-service-prod'`
- `SVC_ENV=test` → `env: 'test'`, DB `mongodb://localhost:27017/ipfs-service-test`

| Env Var | Config Property | Default (`config/env/common.js`) | Purpose |
|---|---|---|---|
| `SVC_ENV` | `env` / `isProduction` | `'development'` (`'dev'`) | Selects `development` / `prod` / `test` config |
| `PORT` | `port` | `5020` | HTTP server port |
| `DBURL` | `database` (prod only) | `mongodb://172.17.0.1:5555/ipfs-service-prod` | Production MongoDB URI |
| `NO_MONGO` | `noMongo` | `false` | Disables MongoDB connection, `/auth`, `/users`, and admin seed |
| `PEARSON_API_URL` | `pearsonApiUrl` | `'http://localhost:5001'` | Base URL of `pearson-api` |
| `PEARSON_AUTH_EMAIL` | `pearsonAuthEmail` | `''` | Admin email on `pearson-api` (used for `/auth` & `/users/credit/add`) |
| `PEARSON_AUTH_PASS` | `pearsonAuthPass` | `''` | Admin password on `pearson-api` (`<REDACTED>`) |
| `PEARSON_MNEMONIC` | `pearsonMnemonic` | `''` | Master BIP39 mnemonic used to derive per-user BCH deposit addresses (`<REDACTED>`) |
| `RECEIVER_ADDRESS` | `receiverAddress` | `'qz6lf6gpmn3secx73g7ucfcgy8mrh3sz2y2ylk643x'` | Treasury CashAddr where verified BCH payments are swept |
| `ZMQIP` | `zmqIp` | `''` | BCH full node IP for ZMQ `rawtx`/`rawblock` |
| `ZMQPORT` | `zmqPort` | `''` | BCH full node ZMQ port |
| `STRIPE_SECRET_KEY` | `stripeSecretKey` | `''` | Stripe API secret key (`<REDACTED>`) |
| `STRIPE_SUCCESS_URL` | `stripeSuccessUrl` | `'http://localhost:5020/payments/stripe/success'` | Redirect URL for Stripe Hosted Checkout (appends `?session_id={CHECKOUT_SESSION_ID}`) |
| `STRIPE_CANCEL_URL` | `stripeCancelUrl` | `'http://localhost:5020/payments/stripe/cancel'` | Cancel redirect URL for Stripe Hosted Checkout |
| `MNEMONIC` | `mnemonic` | `''` | Optional default startup wallet mnemonic (`<REDACTED>`) |
| `WALLET_FILE` | `walletFile` | `<root>/wallet.json` | Optional `psf-bch-wallet` JSON file |
| `WALLET_INTERFACE` | `walletInterface` | `'web3'` | `'web3'` (`consumer-api`) or `'web2'` (`rest-api`) |
| `APISERVER` | `apiServer` | `'https://api.fullstack.cash/v5/'` (web2) / `'https://free-bch.fullstack.cash/'` (web3) | BCH API URL |
| `WALLET_AUTH_PASS` | `authPass` | `''` | Basic auth password for web2 `bch-api` (`<REDACTED>`) |
| `GET_JWT_AT_STARTUP` | `getJwtAtStartup` | `false` | Fetch FullStack.cash JWT on boot |
| `AUTHSERVER` | `authServer` | `'https://auth.fullstack.cash'` | FullStack.cash auth server |
| `FULLSTACKLOGIN` | `fullstackLogin` | `'demo@demo.com'` | FullStack.cash account email |
| `FULLSTACKPASS` | `fullstackPassword` | `'demo'` | FullStack.cash account password (`<REDACTED>`) |
| `DISABLE_IPFS` | `useIpfs` (inverted) | `true` (enabled) | Set any truthy value to skip Helia + JSON-RPC |
| `ENABLE_CIRCUIT_RELAY` | `isCircuitRelay` | `false` | Run Helia node as Circuit Relay v2 server |
| `CR_DOMAIN` | `crDomain` | `''` | SSL domain for browser WebSocket circuit relay |
| `COORD_NAME` | `announceJsonLd.name` | `'ipfs-bch-wallet-service'` | Service name announced in `helia-coord` JSON-LD |
| `WEB2_API` | `announceJsonLd.web2Api` | `null` | Advertised public HTTP endpoint in JSON-LD |
| `IPFS_TCP_PORT` | `ipfsTcpPort` | `4001` | libp2p TCP listen port |
| `IPFS_WS_PORT` | `ipfsWsPort` | `4003` | libp2p WebSocket listen port |
| `IPFS_HOST` / `IPFS_API_PORT` | `ipfsHost` / `ipfsApiPort` | `'localhost'` / `5001` | Legacy external go-ipfs settings (unused by Helia) |
| `DEBUG_LEVEL` | `debugLevel` | `2` | `helia-coord` verbosity (`0`–`3`) |
| `EMAILSERVER` / `EMAILUSER` / `EMAILPASS` | `emailServer` / `emailUser` / `emailPassword` | `'mail.someserver.com'` / `'noreply@someserver.com'` / `<REDACTED>` | Nodemailer SMTP (port `587`, `secure: false`) |

### Hardcoded Payment Brackets (`config/env/common.js:174-177`)

| `type` | `priceUSD` | `creditsQuantity` | Effective $/credit |
|---|---|---|---|
| `1` | `2.99` | `3` | ~$0.997 |
| `2` | `4.99` | `10` | ~$0.499 |

> **Security Note:** `config.token` (`<REDACTED>`), `config.session` (`<REDACTED>`), and `config.logPass` (`'test'`) are hardcoded across `dev`, `prod`, and `test` with **no environment variable override** (`config/env/{common,development,production,test}.js`).

---

## 4. Data Models & Entities

### 4.1 `user` Model (`payment-api/src/adapters/localdb/models/users.js`)

| Field | Mongoose Type | Constraints / Default | Notes |
|---|---|---|---|
| `_id` | `ObjectId` | auto | Referenced by `Payment.userId` |
| `type` | `String` | default `'user'` | `'user'` or `'admin'` |
| `name` | `String` | optional | Display name |
| `username` | `String` | optional | Boilerplate field |
| `password` | `String` | `required: true` | Bcrypt-hashed (`genSalt(10)`) in `pre('save')`. When synced from `pearson-api`, set to `pearsonUser._id`. |
| `email` | `String` | `required: true`, `unique: true` | Login identifier |
| `pearsonId` | `String` | optional (NOT `unique` in schema) | Corresponding `pearson-api` `user._id` |
| `walletIndex` | `Number` | `required: true`, `unique: true` | BIP44 derivation index (`m/44'/245'/0'/0/<walletIndex>`) |
| `walletAddress` | `String` | `required: true`, `unique: true` | Derived BCH CashAddr deposit address |
| `lastPaymentTime` | `Number` | default `0` | Epoch ms set by ZMQ when a tx hits `walletAddress` |
| `lastReviewTime` | `Number` | default `0` | Epoch ms set by `reviewPayments()` after sweeping & crediting |

Methods: `validatePassword(password)` (bcrypt compare), `generateToken()` (`jwt.sign({ id: user.id }, config.token)` — no expiration claim).

Entity (`src/entities/user.js`): Requires `email` (string) and `password` (string); passes through optional `pearsonId`. Notice `name` and `username` are **stripped** by `UserEntity.validate()` during `createUser`!

### 4.2 `payment` Model (`payment-api/src/adapters/localdb/models/payment.js`)

| Field | Mongoose Type | Constraints / Default | Notes |
|---|---|---|---|
| `_id` | `ObjectId` | auto | Passed to Stripe as `metadata.paymentId` |
| `createdAt` | `Number` | `required: true` | Epoch ms (`Date.now()`) |
| `userId` | `String` | `required: true` | **Stores `payment-api` `user._id`** (despite the misleading comment `// pearson-api user id` in `payment.js:6`) |
| `priceSats` | `Number` | `required: true` | Satoshis due (`0` for Stripe payments) |
| `priceUSD` | `Number` | `required: true` | Copied from `config.paymentTypes[type].priceUSD` |
| `status` | `String` | `required: true` | `'in-process'` \| `'completed'` \| `'cancelled'` |
| `creditsQuantity` | `Number` | `required: true` | Copied from `config.paymentTypes[type].creditsQuantity` |
| `completedAt` | `Number` | optional | Set on Stripe completion and cancellation; **omitted** on BCH completion |
| `type` | `Number` | optional (validated required in Entity) | `1` or `2` (key into `config.paymentTypes`) |
| `txs` | `Array` | default `[]` | BCH txids appended by ZMQ `reviewAddress()` |
| `paymentMethod` | `String` | `required: true`, default `'Blockchain'` | `'Blockchain'` or `'Stripe'` |
| `stripeSessionId` | `String` | optional | Populated for Stripe Hosted Checkout |
| `stripePaymentIntentId` | `String` | optional | Populated for Stripe Embedded PaymentIntent |

Entity (`src/entities/payment.js`): Validates `userId` (non-empty string), `type` (truthy number), and `paymentMethod` (`'Blockchain'` or `'Stripe'`, default `'Blockchain'`).

---

## 5. Payment Processing Flows & Adapters

### 5.1 Bitcoin Cash (BCH) + ZMQ Flow (`src/adapters/zmq.js`, `src/use-cases/user.js`, `src/use-cases/payment.js`)

1. **Address Assignment (`UserLib.createUser` → `getWalletSequence`):**
   - Queries `UserModel.find({})`, takes `users[users.length - 1].walletIndex + 1` (or `0` if empty), derives `m/44'/245'/0'/0/${walletIndex}` from `config.pearsonMnemonic`, and persists `walletAddress` and `walletIndex`.
2. **Payment Creation (`PaymentUseCases.createPayment`):**
   - Enforces at most **one** `'in-process'` payment per `userId` (`findOne({ userId, status: 'in-process' })`).
   - Fetches live BCH/USD exchange rate via `new BchWallet(null, walletConfig).getUsd()`.
   - Calculates `priceSats = bchjs.BitcoinCash.toSatoshi((priceUSD / bchToUSDPrice).toFixed(8))` and saves with `status: 'in-process'`.
3. **Real-Time Detection (`ZMQ` adapter, `src/adapters/zmq.js`):**
   - Subscribes to `'raw'` on `tcp://${zmqIp}:${zmqPort}`.
   - On `rawtx`, decodes with `BitcoinCashZmqDecoder('mainnet')`, converts each output's `scriptPubKey.addresses` to CashAddr via `Address.toCashAddress()`, and checks `Users.findOne({ walletAddress })`.
   - Deduplicates txids against `Payments.findOne({ txs: txid })` (necessary because ZMQ sees transactions in mempool and again on confirmation).
   - If the user has an `'in-process'` payment, appends `txid` to `payment.txs` and sets `user.lastPaymentTime = Date.now()`.
4. **Periodic Verification & Sweep (`TimerControllers.reviewPayments` every 30s → `UserLib.reviewPayments`):**
   - Filters all users where `lastPaymentTime > lastReviewTime`.
   - For each user with an `'in-process'` payment, re-derives `m/44'/245'/0'/0/${user.walletIndex}` from `config.pearsonMnemonic` and calls `userWallet.getBalance()`.
   - Applies a **2% underpayment tolerance**: requires `balance >= payment.priceSats - (payment.priceSats * 0.02)` (supports partial/multi-tx accumulation).
   - Sweeps the **entire address balance** to `config.receiverAddress` via `userWallet.sendAll(config.receiverAddress)` (leaving the deposit address at 0 sats for future payments).
   - Calls `adapters.tokenTiger.addCredits({ qty: payment.creditsQuantity, userId: user.pearsonId })`.
   - Updates `user.lastReviewTime = Date.now()` and `payment.status = 'completed'`.

### 5.2 Stripe Flow (`src/adapters/stripe.js`, `src/use-cases/payment.js`)

There are **no Stripe webhooks**; settlement is triggered by the client calling `POST /payments/stripe/verify/:id`.

1. **Create (`POST /payments` with `paymentMethod: 'Stripe'`):**
   - Sets `priceSats = 0`, saves the `Payment` document first so `_id` exists for Stripe metadata.
   - **Embedded mode (`stripeUiMode: 'embedded'`):** Calls `stripe.paymentIntents.create({ amount: Math.round(priceUSD * 100), currency: 'usd', automatic_payment_methods: { enabled: true }, metadata: { paymentId, creditsQuantity } })`, saves `stripePaymentIntentId`, returns `{ payment, clientSecret }`.
   - **Hosted Checkout mode (default):** Calls `stripe.checkout.sessions.create` (`payment_method_types: ['card']`, `mode: 'payment'`, `success_url: "${stripeSuccessUrl}?session_id={CHECKOUT_SESSION_ID}"`, `cancel_url: stripeCancelUrl`, `metadata: { paymentId }`), saves `stripeSessionId`, returns `{ payment, checkoutUrl }`.
2. **Verify & Credit (`POST /payments/stripe/verify/:id`):**
   - Checks caller is `payment.userId` or `'admin'`. Idempotent if `payment.status === 'completed'`.
   - Retrieves PaymentIntent (requires `intent.status === 'succeeded'`) or Checkout Session (requires `session.payment_status === 'paid'`); otherwise throws HTTP `422`.
   - Calls `completeStripePayment()`: looks up `UserModel.findById(payment.userId)`, calls `adapters.tokenTiger.addCredits({ qty: payment.creditsQuantity, userId: user.pearsonId })`, sets `status = 'completed'` and `completedAt = Date.now()`.
3. **Cancel (`PUT /payments/cancel/:id`):**
   - Calls `stripe.paymentIntents.cancel(stripePaymentIntentId)` or `stripe.checkout.sessions.expire(stripeSessionId)`, then sets `status = 'cancelled'` and `completedAt = Date.now()`.

### 5.3 `pearson-api` Bridge (`src/adapters/token-tiger.js`) & Timers (`src/controllers/timer-controllers.js`)

- **Authentication:** Calls `POST ${pearsonApiUrl}/auth` with `{ email: pearsonAuthEmail, password: pearsonAuthPass }` at startup and every **6 hours** (`TimerControllers.renewTokenTigerJWT`, `60000 * 60 * 6` ms). The account **must** have `type: 'admin'` on `pearson-api` because `POST /users/credit/add` requires `ensureAdmin`.
- **Credit Top-Up:** Calls `POST ${pearsonApiUrl}/users/credit/add` with `Authorization: Bearer <jwt>` and body `{ qty, userId }` (where `userId` is `user.pearsonId`).
- **Backfill Script:** `payment-api/util/users/sync-users.js` authenticates as admin on `pearson-api`, fetches `GET /users`, and imports missing users into `payment-api` with `password: _id` and `pearsonId: _id`.

### 5.4 Helia / IPFS & `helia-coord` (`src/adapters/ipfs/`)

- Uses persistent blockstore/datastore under `payment-api/.ipfsdata/ipfs/{blockstore,datastore}` and auto-generates a keychain seed in `.ipfsdata/ipfs/seed.json` (`ipfs.js:132-153, 258-281`).
- Listens on `/ip4/127.0.0.1/tcp/0`, `/ip4/0.0.0.0/tcp/${ipfsTcpPort}`, `/ip4/0.0.0.0/tcp/${ipfsWsPort}/ws` using `noise()`, `yamux()`, `identify()`, `gossipsub`, and optional `circuitRelayServer`.
- Subscribes to pubsub channel `'psf-ipfs-chat-001'` and attaches `JSONRPC.router` to `ipfsCoord.privateLog` and `ipfsCoord.adapters.pubsub.privateLog`.

---

## 6. Known Quirks, Security Risks, and Doc Drift

| Category | Location | Finding |
|---|---|---|
| **Critical Security** | `config/env/*.js` | `config.token` (`<REDACTED>`), `config.session` (`<REDACTED>`), and `config.logPass` (`'test'`) are hardcoded with no env override. |
| **Security** | `src/adapters/wallet.adapter.js:73` | Logs `Wallet mnemonic: ...` in plaintext to stdout at startup. |
| **Security** | `src/adapters/contact.js:10`, `rest-api/contact/controller.js:8` | Globally disables TLS certificate verification (`process.env.NODE_TLS_REJECT_UNAUTHORIZED = '0'`). |
| **Access Control** | `rest-api/payments/index.js`, `rest-api/users/index.js` | `GET /users/address/:id` is public; `/payments` CRUD endpoints (except `/stripe/verify/:id`) only check `ensureUser`, allowing any authenticated user to read/cancel/delete/create payments for any `userId`. |
| **Bug** | `src/use-cases/user.js:264-319` | `reviewPayments()` does **not** filter by `paymentMethod: 'Blockchain'`. If a user with an `'in-process'` Stripe payment (`priceSats: 0`) receives any BCH to their address, `balance < 0` is false, causing BCH sweep and premature credit issuance. Also catches per-user errors with empty `continue` (no logging) and omits `payment.completedAt`. |
| **Bug** | `src/use-cases/user.js:199-203` | `getWalletSequence()` reads `users[users.length - 1]` without sorting by `walletIndex`, risking `walletIndex` duplicate-key collisions if documents are deleted or returned unsorted. (`util/users/createUsers.js` properly uses `.sort({ walletIndex: -1 })`.) |
| **Bug** | `src/controllers/timer-controllers.js:49-51` | `stopTimers()` clears `reviewPaymentTimer` but never clears `renewJWTTimer`. |
| **Memory Leak** | `src/adapters/zmq.js:20-21, 67, 73` | `txQueue` and `blockQueue` push every mainnet BCH txid and block forever without draining. |
| **Doc / Comment Drift** | `models/payment.js:6` | Comment says `userId // pearson-api user id`, but code stores `payment-api` `User._id` (verified in `reviewPayments`, `completeStripePayment`, and `verifyStripePayment`). |
| **Doc Drift** | `dev-docs/README.md`, `dev-docs/payment-specs/` | Docs reference `js-ipfs`/`go-ipfs` (code uses Helia 4.2.5), `priceBCH` (code uses `priceSats`), status `'in process'` (code uses `'in-process'`), and `pearsonId` unique (not unique in schema). |
| **Comment Drift** | `config/env/{development,production,test}.js` | Comments mention `KOA_ENV`; actual selector in `config/index.js` is `SVC_ENV`. |
