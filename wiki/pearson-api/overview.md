---
title: "pearson-api Overview & Architecture"
scope: "pearson-api"
repos: ["pearson-api"]
source_files:
  - "pearson-api/package.json"
  - "pearson-api/index.js"
  - "pearson-api/bin/server.js"
  - "pearson-api/config/index.js"
  - "pearson-api/config/passport.js"
  - "pearson-api/config/env/common.js"
  - "pearson-api/config/env/development.js"
  - "pearson-api/config/env/production.js"
  - "pearson-api/config/env/test.js"
  - "pearson-api/src/middleware/index.js"
  - "pearson-api/src/middleware/validators.js"
  - "pearson-api/src/controllers/index.js"
  - "pearson-api/src/controllers/rest-api/index.js"
  - "pearson-api/src/controllers/timer-controllers.js"
  - "pearson-api/src/use-cases/index.js"
  - "pearson-api/src/adapters/index.js"
  - "pearson-api/src/adapters/wlogger/index.js"
  - "pearson-api/src/adapters/wlogger/wlogger.js"
tags: ["pearson-api", "architecture", "clean-architecture", "koa", "config", "startup"]
last_verified: "2026-12-16"
---

# `pearson-api` Overview & Architecture

`pearson-api` (v3.0.0, originally forked from `koa-api-boilerplate`) is the core backend REST API of the Pearson / Token Tiger ecosystem. It manages users, authentication, projects (NFT collections), encrypted/public file uploads, IPFS/Helia/PSFFPP/P2WDB pinning, Bitcoin Cash (BCH) / SLP Type-1 & Type-65 token minting and mutable data updates, bulk tokenization queues, public galleries, credits (integrated with `payment-api`), Terms of Service, and OpenAI helpers.

## Runtime & Stack

| Component | Package / Version (`pearson-api/package.json`) | Notes |
| --- | --- | --- |
| HTTP Framework | `koa` `2.5.0`, `koa-router` `9.0.1`, `koa-bodyparser` `4.2.0`, `koa-body` `4.1.1` | Node.js CommonJS with dynamic `.mjs` imports for Helia |
| Database | `mongoose` `5.11.15` (MongoDB) | 9 Mongoose models in `src/adapters/localdb/models/` |
| Auth | `koa-passport` `4.1.3`, `passport-local` `1.0.0`, `jsonwebtoken` `8.3.0`, `bcryptjs` `2.4.3` | Bearer JWT (`Authorization: Bearer <token>`) + Passport local login |
| File Upload | `tus-node-server` `0.3.2`, `@uppy/core`, `@uppy/tus` | Resumable uploads via `/files` |
| IPFS / Pinning | `helia` `2.1.0`, `helia-coord` `1.5.8`, `ipfs` `0.54.2`, `psffpp` `1.2.0`, `p2wdb` `2.4.1`, `web3.storage` `4.0.0` | Toggleable via `USE_HELIA`, `USE_P2WDB`, `USE_PSFFPP` |
| BCH / SLP | `@psf/bch-js` `6.2.4`, `minimal-slp-wallet` `5.13.2`, `slp-mutable-data` `2.4.0`, `jwt-bch-lib` `1.3.0` | Mainnet BCH/SLP Type-1 & Type-65 NFTs |
| Document Conversion | `libreoffice-convert` `1.0.5` | Requires OS-level LibreOffice (`sudo apt install libreoffice`) |
| AI / Bot / Mail | `openai` `4.8.0`, `node-telegram-bot-api` `0.63.0`, `nodemailer` `6.4.17` | Telegram bot disabled at startup in `bin/server.js` |
| Logging | `winston` `3.3.3`, `winston-daily-rotate-file` `4.5.0`, `koa-logger` `3.1.0` | Daily rotating JSON logs in `logs/` |
| Testing & Lint | `mocha` `8.2.1`, `chai` `4.3.0`, `sinon` `9.2.4`, `nyc` `15.1.0`, `standard` `16.0.3` | Unit, integration, and automated E2E suites |

## Clean Architecture Layers

Dependencies flow strictly inward (`controllers` -> `use-cases` -> `entities`) with external I/O isolated behind `adapters`, wired together via constructor dependency injection in `pearson-api/src/controllers/index.js`.

```mermaid
flowchart TB
  subgraph Entry["Startup (index.js -> bin/server.js)"]
    SRV["Koa Server + Mongoose + Passport + CORS"]
  end

  subgraph Controllers["src/controllers/"]
    REST["rest-api/ (17 route groups)"]
    TIMER["timer-controllers.js (4 intervals)"]
    BOT["chat-bot/ (disabled in bin/server.js)"]
  end

  subgraph UseCases["src/use-cases/"]
    UC["user, project, metadata, token, bulk-payload, gallery, openai, tos, ipfs"]
  end

  subgraph Entities["src/entities/"]
    ENT["User, Token, Metadata, BulkPayload, Gallery"]
  end

  subgraph Adapters["src/adapters/"]
    DB["localdb/ (9 Mongoose models)"]
    IPFS["helia/ or ipfs.js + psffpp + p2wdb + pin-queue"]
    BCH["bch, wallet, tokens, memo, sweep, fullstack"]
    IO["tus-node-server, files, encryption, zip, hash"]
    EXT["payment, openai, nodemailer, wlogger, passport, jwt"]
  end

  SRV --> REST
  SRV --> TIMER
  REST --> UC
  REST --> Adapters
  TIMER --> UC
  TIMER --> Adapters
  UC --> ENT
  UC --> Adapters
```

> **Architectural note:** Several legacy REST controllers (e.g., `chat`, `list`, `contact`, `files`, `hash`, `logapi`, `shadowUser`, and parts of `macro`/`project`/`users`) call `this.adapters.*` directly without a use-case intermediary, whereas newer features (`token`, `metadata`, `gallery`, `bulk-payload`, `openai`, `tos`, `ipfs`) follow the full controller -> use-case -> entity/adapter flow.

## Startup Lifecycle (`index.js` -> `bin/server.js`)

1. **`index.js`** calls `server.startServer()` from `pearson-api/bin/server.js`.
2. **Koa & Mongoose init**: Creates Koa app (`app.keys = [config.session]`) and connects Mongoose to `config.database`.
3. **Middleware pipeline** (registered in order):
   - `koa-logger` (wrapped via `koa-convert`)
   - `koa-bodyparser` (JSON/form body parsing; note `files` and `openai` routes also use `koa-body` for multipart uploads)
   - `koa-generic-session`
   - `errorMiddleware` (`pearson-api/src/middleware/index.js`) — catches thrown errors, sets `ctx.status = err.status || 500`, `ctx.body = err.message`, emits `error`.
   - Static mounts: `/` -> `docs/` (apidoc output), `/logs` -> `config/logs/` (HTML log viewer).
   - `config/passport.js` + `passport.initialize()` + `passport.session()` (local strategy on `email` + `password`).
   - `kcors` with `{ origin: '*', exposeHeaders: ['Content-Disposition'] }` (commented in source as a security risk for production).
4. **Clean Architecture instantiation** (`new Controllers()` in `src/controllers/index.js`):
   - `new Adapters()` instantiates all ~30 adapters; chooses `Helia` vs `IPFSJS` based on `config.useHelia`.
   - `new UseCases({ adapters })` instantiates all 9 use-case libraries and injects `{ metadata, token, gallery }` onto `useCases.bulkPayload.useCases`.
   - `new TimerControllers({ adapters, useCases })` **immediately starts 4 `setInterval` timers** in its constructor (see [Chat-Bot and Background Jobs](./chatbot-and-background-jobs.md)).
   - `new TelegramChatBot({ adapters, useCases })` is instantiated, but `startBot()` is commented out in `bin/server.js`.
5. **Async adapter startup** (skipped when `config.env === 'test'`):
   - `controllers.initAdapters()` -> `adapters.startAdapters()`:
     - Calls `renewBchJS()` (re-instantiates `bch`, `memo`, `wallet`, `p2wdb`, `pinQueue`, `ipfs` (`Helia` or `IPFSJS`), `tokens`, `projectLib`).
     - Calls `pinQueue.initWallet()` (initializes minimal-slp-wallet with `config.pinQueueWif`).
     - Calls `ipfs.startIPFS()` (starts embedded Helia/libp2p or legacy js-ipfs node).
   - Note: `controllers.initUseCases()` exists on `Controllers` but is **never invoked** by `bin/server.js`.
6. **Attach REST controllers**: `controllers.attachRESTControllers(app)` mounts all 17 route groups (`src/controllers/rest-api/index.js`).
7. **Listen**: `app.listen(config.port)` (default `5001`).
8. **Post-listen hooks**:
   - If `config.env === 'test'`: calls `adminLib.createSystemUser()` (creates/persists admin credentials to `config/system-user-test.json`).
   - If `config.env !== 'test'`: calls `bch.getWIFBalance(config.WIF)` to log main app wallet balance.
   - Registers a **24-hour** `setInterval` (`60000 * 60 * 24` ms) invoking `sweep.shadowUserSweep()` to expire old shadow users.

## Configuration & Environment Variables

`pearson-api/config/index.js` selects the environment file via **`PEARSON_ENV`** (default `'development'`), merging `config/env/common.js` with `config/env/${env}.js`.

> **Environment variable quirk:** Comments in `config/env/*.js` and `production/start-production` reference `KOA_ENV`, but `config/index.js` exclusively reads `PEARSON_ENV`. Setting `KOA_ENV` has no effect.

### Environment Profiles

| `PEARSON_ENV` | `config.env` | Default `config.database` | `session` / `token` |
| --- | --- | --- | --- |
| `development` (default) | `'dev'` | `mongodb://localhost:27017/pearson-server-dev` | Hardcoded boilerplate string (`<REDACTED>`) |
| `production` | `'prod'` | `mongodb://localhost:27017/pearson-server-prod` | Hardcoded boilerplate string (`<REDACTED>`) |
| `test` | `'test'` | `mongodb://localhost:27017/pearson-server-test` | Hardcoded boilerplate string (`<REDACTED>`) |

### All Environment Variables (`config/env/common.js`)

| Env Var | Config Property | Default / Shape | Purpose |
| --- | --- | --- | --- |
| `PEARSON_ENV` | (loader in `config/index.js`) | `'development'` | Selects `env/{development,production,test}.js` |
| `PORT` | `port` | `5001` | HTTP server port |
| `WIF` | `WIF` | `<REDACTED>` (hardcoded fallback) | Main BCH wallet WIF for blockchain writes & project top-ups |
| `PIN_QUEUE_WIF` | `pinQueueWif` | `<REDACTED>` (hardcoded fallback) | BCH wallet WIF for `pin-queue` adapter |
| `PSFFPP_WIF` | `psffppWIF` | `<REDACTED>` (hardcoded fallback) | BCH wallet WIF for PSFFPP pinning |
| `WEB3TOKEN` | `web3Token` | `''` | Web3.storage token |
| `FILECOIN_API_KEY` | `filecoinApiKey` | `<REDACTED>` (hardcoded fallback) | Web3.storage Filecoin JWT |
| `EMAILSERVER` | `emailServer` | `'mail.launchpadip.net'` | SMTP host for `nodemailer` |
| `EMAILUSER` | `emailUser` | `'noreply@launchpadip.net'` | SMTP username |
| `EMAILPASS` | `emailPassword` | `<REDACTED>` | SMTP password |
| `CONTACTUS` | `contactUs` | `'dhumgon@gmail.com'` | Recipient for `/contact` emails |
| `FULLSTACK_LOGIN` | `fullstackLogin` | `'test@test.com'` | FullStack.cash auth email |
| `FULLSTACK_PASS` | `fullstackPass` | `<REDACTED>` | FullStack.cash password |
| `FULLSTACK_AUTH` | `fullstackAuthServer` | `'https://auth.fullstack.cash'` | FullStack.cash auth URL |
| `FULLSTACK_SERVER` | `fullstackServer` | `'https://api.fullstack.cash/v5/'` | FullStack.cash REST API URL |
| `FULLSTACK_AUTH_PASS` | `fullstackAuthPass` | `''` | FullStack.cash secondary auth pass |
| `GATEWAY` | `gateway` | `'https://files.tokentiger.com/ipfs/view/'` | Public IPFS gateway URL prefix |
| `P2WDB_PIN_SRVC` | `p2wdbPinSrvc` | Multiaddr (`/ip4/137.184.13.92/tcp/4001/p2p/...`) | P2WDB pinning peer multiaddr |
| `PSFFPP_PIN_SRVC` | `psffppPinSrvc` | Multiaddr (`/ip4/64.23.142.188/tcp/4001/p2p/...`) | PSFFPP pinning peer multiaddr |
| `IPFS_STAGE_SERVER` | `ipfsStageServer` | `'https://stage-file.tokentiger.com'` | Remote staging IPFS server URL |
| `TOKEN_CREATION_THRESHOLD` | `tokenCreationSatsThreshold` | `50000` (sats) | Min project wallet balance / top-up threshold |
| `OPENAI_JWT` | `openaiJWT` | `<REDACTED>` (hardcoded fallback) | OpenAI API key |
| `BOTTELEGRAMTOKEN` | `botTelegramToken` | `<REDACTED>` (hardcoded fallback) | Telegram Bot API token |
| `USE_HELIA` | `useHelia` | `false` (`!!process.env.USE_HELIA`) | `true` uses Helia; `false` uses legacy `ipfs` (js-ipfs) |
| `USE_P2WDB` | `useP2WDB` | `false` (`!!process.env.USE_P2WDB`) | Enables P2WDB pinning path |
| `USE_PSFFPP` | `usePSFFPP` | `false` (`!!process.env.USE_PSFFPP`) | Enables PSFFPP pinning path |
| `DEBUG_LEVEL` | `debugLevel` | `0` (`0`–`3`) | `helia-coord` verbosity |
| `PAYMENT_API` | `paymentApi` | `'http://localhost:5020'` | Base URL for `payment-api` service |
| `MARKET_FEE` | `marketFee` | `1` (float, in credits) | Marketplace credit fee |

### Hardcoded Constants (`config/env/common.js`)

| Property | Value | Purpose |
| --- | --- | --- |
| `jwtExpiration` | `'24 hours'` | Default JWT expiry (`src/adapters/jwt.js`) |
| `logPass` | `'test'` (`<REDACTED>` in prod) | Password checked by `POST /logapi` |
| `piningServiceThreshold` | `100000` (sats) | Pinning service wallet threshold |
| `creditPerRequest` | `1` | Credits loaded per free-credit claim |
| `maxFreeCredit` | `10` | Maximum free credits per account |
| `timeRequeriment` | `24` (hours) | Cooldown between free-credit claims (note spelling `Requeriment`) |
| `tokenizationCreditCost` | `1` | Credits deducted per single/bulk token mint |
| `maxBulkPayload` | `10` | Max items per single bulk enqueue/append request |
| `mutableUpdateCreditCost` | `0.1` | Credits deducted per mutable data update |
| `exportCreditCost` | `0.1` | Credits deducted per token export/transfer |
| `apiInfo` / `announceJsonLd` | Token Tiger WebAPI JSON-LD | Advertised over `helia-coord` |

## Authentication & Middleware Pattern

`pearson-api/src/middleware/validators.js` exports a `Validators` class with three methods:
- `ensureUser(ctx)` — extracts Bearer JWT from `Authorization` header, verifies with `config.token`, loads `User.findById(decoded.id, '-password')` into `ctx.state.user`, returns `true` or calls `ctx.throw(401, ...)`.
- `ensureAdmin(ctx)` — same as `ensureUser`, plus asserts `ctx.state.user.type === 'admin'`.
- `ensureTargetUserOrAdmin(ctx)` — same as `ensureUser`, plus asserts `ctx.state.user._id.toString() === ctx.params.id.toString()` OR `ctx.state.user.type === 'admin'`.

> **Important implementation detail:** None of these validator methods invoke `next()`. Instead, route handlers in `src/controllers/rest-api/*/index.js` explicitly `await this.validators.ensureUser(ctx)` (and then invoke the controller method) inside a wrapper method on the router class.

## Error Handling & Logging

- **Global error handler** (`src/middleware/index.js`): Catches unhandled errors, sets `ctx.status = err.status || 500`, `ctx.body = err.message`, and emits `error` on the Koa app. Individual controllers typically also implement a `handleError(ctx, err)` method that maps `err.status` (default `422` in most controllers!) and returns `err.message`.
- **Winston logger** (`src/adapters/wlogger/`): Daily-rotating JSON files at `logs/koa-${config.env}-YYYY-MM-DD.log` (`maxSize: '1m'`, `maxFiles: '5d'`, level `verbose`) plus console transport at level `info`. Logs are also readable via `POST /logapi` and the static viewer at `/logs`.

## Testing & Tooling (`package.json`)

| Script | Command | Notes |
| --- | --- | --- |
| `npm start` | `node index.js` | Starts in `development` unless `PEARSON_ENV` is set |
| `npm run start:production` | `PEARSON_ENV=production node index.js` | Production mode |
| `npm run test:unit` | `export PEARSON_ENV=test && mocha --recursive --exit --timeout 15000 test/unit/` | 100+ unit tests with Sinon mocks |
| `npm run test:e2e:auto` | `export PEARSON_ENV=test && mocha --exit --timeout 15000 test/e2e/automated/` | 14 automated REST E2E specs (`a01`–`a15`) against local MongoDB |
| `npm test` / `npm run test:all` | `nyc --reporter=text mocha ... test/unit test/e2e/automated/` | Full unit + automated E2E with NYC coverage |
| `npm run test:integration` | `PEARSON_ENV=test mocha --timeout 15000 test/integration --exit` | Integration specs |
| `npm run lint` | `standard --env mocha --fix` | JavaScript Standard Style |
| `npm run docs` | `apidoc -i src/ -o docs` | Regenerates static apidoc HTML served at `/` |

## Related Wiki Pages

- [Data Models & Entities](./data-models.md)
- [REST API Reference](./rest-api-reference.md)
- [Use Cases & Business Logic](./use-cases-and-business-logic.md)
- [Adapters & Integrations](./adapters-and-integrations.md)
- [Chat-Bot, Timers & Operational Scripts](./chatbot-and-background-jobs.md)
- [Doc Drift & Quirks](./doc-drift-and-quirks.md)
