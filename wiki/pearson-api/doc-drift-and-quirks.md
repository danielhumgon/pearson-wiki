---
title: "pearson-api Documentation Drift, Bugs & Engineering Quirks"
scope: "pearson-api"
repos: ["pearson-api"]
source_files:
  - "pearson-api/bin/server.js"
  - "pearson-api/config/index.js"
  - "pearson-api/config/env/common.js"
  - "pearson-api/config/env/production.js"
  - "pearson-api/production/Dockerfile"
  - "pearson-api/production/start-production"
  - "pearson-api/src/controllers/rest-api/macro/index.js"
  - "pearson-api/src/controllers/rest-api/macro/controller.js"
  - "pearson-api/src/controllers/rest-api/contact/controller.js"
  - "pearson-api/src/controllers/rest-api/files/controller.js"
  - "pearson-api/src/controllers/rest-api/list/controller.js"
  - "pearson-api/src/controllers/rest-api/openai/index.js"
  - "pearson-api/src/controllers/rest-api/token/index.js"
  - "pearson-api/src/controllers/timer-controllers.js"
  - "pearson-api/src/use-cases/user.js"
  - "pearson-api/src/use-cases/token-use-cases.js"
  - "pearson-api/src/use-cases/metadata-use-cases.js"
  - "pearson-api/src/use-cases/bulk-payload-use-cases.js"
  - "pearson-api/src/use-cases/project-use-cases.js"
  - "pearson-api/src/adapters/project.js"
  - "pearson-api/src/adapters/encryption.js"
  - "pearson-api/src/adapters/encryption-data.js"
  - "pearson-api/src/adapters/bch.js"
  - "pearson-api/src/adapters/hash.js"
  - "pearson-api/src/adapters/helia/index.js"
  - "pearson-api/docs/BULK-TOKENIZATION.md"
  - "pearson-api/diagram-docs/README.md"
tags: ["pearson-api", "doc-drift", "bugs", "security", "quirks", "technical-debt"]
last_verified: "2026-12-16"
---

# `pearson-api` Documentation Drift, Bugs & Engineering Quirks

This page catalogs every verified mismatch between existing documentation (`diagram-docs/`, apidoc comments, `production/`) and current code, plus high-impact security, reliability, and data-integrity pitfalls any LLM or engineer building on `pearson-api` must know.

---

## 1. Critical Security Risks & Access-Control Bugs

| Severity | Issue | Exact Location | Impact |
| --- | --- | --- | --- |
| **Critical** | **Unauthenticated `POST /macro/replicate`** | `src/controllers/rest-api/macro/index.js:65` | Router defines `this.replicate` (with `ensureUser`) at line 89, but line 65 wires `this.macroRESTController.replicate` directly, bypassing auth completely. Any anonymous caller can trigger BCH minting & IPFS replication on existing tokens. |
| **Critical** | **`GET /users` and `GET /users/:id` leak private wallet secrets** | `src/use-cases/user.js:167,181` | Only `-password` is excluded. Any authenticated user calling `GET /users` or `GET /users/:id` receives every user's 12-word BCH `mnemonic`, all `nftSharedCollections[].wif` private keys, and `emailVerificationCode`! |
| **Critical** | **Hardcoded fallback secrets & JWT secret in source** | `config/env/common.js`, `config/env/*.js` | Fallback WIFs, OpenAI key, Telegram token, Filecoin JWT, SMTP password, and JWT signing secret (`config.token`) are hardcoded in git. Production **must** override all via env vars (and `config.token` / `config.session` currently have NO env var override at all!). |
| **Critical** | **Global TLS verification disabled** | `src/controllers/rest-api/contact/controller.js:6`, `src/adapters/contact.js:6` | Sets `process.env.NODE_TLS_REJECT_UNAUTHORIZED = '0'` at module load time, disabling TLS cert verification for all outbound HTTPS requests across the entire process. |
| **High** | **Unauthenticated SSRF on `POST /openai/download`** | `src/controllers/rest-api/openai/index.js:66`, `src/adapters/openai.js:50` | `ensureUser` is commented out; `axios.get(url)` fetches arbitrary caller-controlled URLs and writes them to `./files/studio-*.png` before streaming back. |
| **High** | **Unauthenticated TUS file uploads (`POST/PATCH /files`)** | `src/controllers/rest-api/files/index.js:46-47` | No auth check and no path-traversal sanitization on `decodedFileName` before `fs.renameSync('files/...')`. |
| **High** | **Weak AES encryption (static IV & static salt / MD5 key)** | `src/adapters/encryption.js:52-56`, `src/adapters/encryption-data.js:29-38` | Uses hardcoded static IV `'abcdefghijklmnop'` for every file and OP_RETURN hash, static salt `'salt'` in `scryptSync`, and MD5 hex as the AES-256 key in `encryption-data.js`. |
| **Medium** | **Wildcard CORS (`origin: '*'`) enabled in all environments** | `bin/server.js:61` | Commented in source as *"THIS IS A SECURITY RISK. COMMENT OUT FOR PRODUCTION"*, yet active in production. |

---

## 2. Verified Functional Bugs & Pitfalls

| Area | Bug / Pitfall | Exact Location |
| --- | --- | --- |
| **Project mnemonic loss on update** | `PUT /projects/:id` runs `getProject` (which strips `-meta.mnemonic`) before `updateProject`; `updateProject` copies `existingProject.meta.mnemonic` (now `undefined`) onto `newData.meta.mnemonic` when `newData.meta` is present, risking wiping the project wallet mnemonic! | `src/adapters/project.js:176-180,221-223` |
| **Broken `POST /metadatas/icon` on tokenized payloads** | Calls `adapters.tokens.updateMutableData(mspWif, payloadId, iconUrl)` with legacy 3-arg string signature; `adapters/tokens.js` requires `(mspWif, mutableDataObject)` and throws. | `src/use-cases/metadata-use-cases.js:1020`, `src/adapters/tokens.js:56` |
| **`POST /lists` ignores request body** | Validates `ctx.request.body.list` then runs `new this.List()` without passing `_list`, saving an empty list every time. | `src/controllers/rest-api/list/controller.js:75` |
| **`removeTxidFromArray` deletes wrong token** | If `tokenId` is missing (`findIndex === -1`), `tokens.splice(-1, 1)` silently deletes the **last** token in `project.tokens`. | `src/use-cases/project-use-cases.js:360-363` |
| **TUS upload listener leak** | `TUS` exports a singleton `tusServer`, and `FilesController.addFile` registers a new `tusServer.on(EVENT_UPLOAD_COMPLETE, ...)` listener on every `POST`/`PATCH` request. | `src/adapters/tus-node-server.js:7`, `src/controllers/rest-api/files/controller.js:27` |
| **`BCH.createWallet` shared singleton** | Writes `mnemonic`, `cashAddress`, `WIF`, `seeds` into a module-level `const walletInfo = {}`, causing race conditions under concurrent user/project creations. | `src/adapters/bch.js:13,35-73` |
| **Helia vs legacy IPFS incompatibilities** | 1) When `USE_HELIA` is false (default), `TimerControllers` calls `connectToPinP2WDBSrvc()` & `connectToPinPSFFPPSrvc()` every 2 min, which don't exist on `IPFSJS`. 2) When `USE_HELIA` is true, `HeliaIPFS.getContent()` always writes to `files/` (breaking encrypted `downloadFiles`/`showFiles`), and `HashLib` bypasses DI to instantiate legacy `IPFSJS`. | `src/controllers/timer-controllers.js:65,82`, `src/adapters/helia/index.js:167`, `src/adapters/hash.js:11-12` |
| **Bulk tokenization crash strands project** | `BulkPayload.processingStartedAt` is never checked; a crash (including the daily 3 AM UTC-4 `rebootApp` `process.exit()`!) while a row is `processing` permanently blocks that `projectId` from minting future bulk jobs. Also, mid-loop DB error in `createBulkPayload` refunds credits without deleting already-inserted `queued` rows. | `src/use-cases/bulk-payload-use-cases.js:85-113,515-525`, `src/controllers/timer-controllers.js:115` |
| **`encryptFiles`/`decryptFiles` early resolve** | Calls `resolve(true)` inside `fileNames.map(async ...)` when the *first* file finishes, racing when multiple files (e.g., original + converted PDF) are encrypted. | `src/adapters/encryption.js:103-118,199-208` |
| **Hardcoded gateway URLs** | `MacroController.replicate` and `TokenUseCases.sellToken` hardcode `'https://files.tokentiger.com/ipfs/view'` instead of `config.gateway`. | `macro/controller.js:292`, `token-use-cases.js:939` |
| **Email regex rejects >3-char TLDs** | Regex `/^\w+([\.-]?\w+)*@\w+([\.-]?\w+)*(\.\w{2,3})+$/` rejects valid modern domains like `.info`, `.tech`, `.email`, `.studio`. | `models/users.js:27`, `models/shadow-user.js:13`, `adapters/nodemailer.js:40` |
| **`updateUser` admin check uses target's type** | Checks `existingUser.type !== 'admin'` instead of the calling admin's role, preventing an admin from promoting a regular user. | `src/use-cases/user.js:248-261` |
| **`user.share` duplicate check typo** | Checks `val === share.payloadId` instead of `share.metadataId`. | `src/use-cases/user.js:402` |
| **Silent `wlogger.error('...'.err)` typos** | Uses property access `.err` on a string literal (evaluates to `undefined`) instead of comma `, err`. | `tos/controller.js:41,53`, `users/controller.js:143` |
| **`token.mutableDataAdress` typo** | Mongoose schema and entity spell `mutableDataAdress` with one `d`. All API consumers must match this exact spelling. | `models/token.js:5`, `entities/token.js:8` |
| **`validateEmailVerificationCode` type strictness** | Compares `user.emailVerificationCode.toString() !== code` with strict inequality; JSON numeric `code` will fail. | `src/use-cases/user.js:1185` |
| **Stale `Token.tokenData` cache** | `POST /token/data` caches `walletData.getTokenData(id)` in MongoDB indefinitely; only cleared by `handleMutableDataPin` after a PSFFPP mutable update. | `src/use-cases/project-use-cases.js:234-244` |

---

## 3. Documentation Drift (`diagram-docs/`, apidoc, `production/`)

| Doc Source | Documented Behavior | Actual Verified Code Behavior |
| --- | --- | --- |
| `config/env/*.js` & `production/start-production` | Says environment is selected via `KOA_ENV` and prod Mongo uses port `5555` | `config/index.js` reads **`PEARSON_ENV`**; `config/env/production.js` connects to `mongodb://localhost:27017/pearson-server-prod` |
| `production/Dockerfile` | Clones `christroutner/koa-api-boilerplate` on Node 10 | Stale boilerplate artifact, not usable for current `pearson-api` |
| `diagram-docs/mutable-data-update/README.md` | `POST /token/mutabledata/update` with `{ tokenId, mutableData, fileReference }`; uploads via Web3.storage | Mounted at **`POST /token/update/mutable`** with **`{ tokenId, customData, fileName }`**; uses local IPFS + PSFFPP (`web3.storage` deprecated) |
| `diagram-docs/tokentiger-credits/README.md` | Routes `GET/POST user/email/verification`, `POST /credit/load`; hides `emailVerificationCode`; resets verification on email change; enforces `freeCreditLimit` (10); users start with 0 credits | Routes are `/users/email/verification` & `/users/credit/load`; `emailVerificationCode` is exposed; email change does not reset verification; `freeCreditLimit` check is commented out; new users get **3 credits** |
| `diagram-docs/user-credits/user-credit-spec.md` | PayPal payments | Actual `payment-api` implements **Stripe Checkout** + **BCH (ZMQ)** |
| `diagram-docs/paying-from-projects/README.md` | 60,000 sats threshold; project wallet pays token data pinning | Threshold is **`50000`** sats; P2WDB uses `pinQueueWif` and PSFFPP uses `psffppWIF`; exports/burns/redeems/mutable updates still spend 4,000 sats from main app WIF |
| `diagram-docs/telegram-bot/README.md` | Full Telegram bot running inside `pearson-api` with `/maketoken` & `/collections` | Bot startup is commented out in `bin/server.js` ("moved to its own repository"); `/collections` & `/maketoken` are stubs |
| `diagram-docs/tokenize-payload/README.md` | Uploads mutable data to Filecoin (`web3.storage`) | `web3.storage.js` is deprecated & unwired; uses local IPFS/Helia + P2WDB/PSFFPP |
| `docs/BULK-TOKENIZATION.md` | Very accurate & recent audit of the bulk pipeline | Verified accurate against code (only line-number references in `metadata-use-cases.js` shifted slightly after `downloadFiles` zip-naming updates) |
| Inline `@api` comments across controllers | Says `/payloads` (actual `/metadatas`), `POST /macro/payload` (actual `POST /macro/metadata`), `POST /token/sell/remove` (actual `POST /token/sell/cancel`), `POST /ipfs` (actual `POST /ipfs/pin`), `POST /auth` `username` (actual `email`), `DELETE /projects/:id` & `DELETE /gallery/:id` `@apiPermission user` (actual `Admin`) | Always trust router files (`src/controllers/rest-api/*/index.js`) over `@api` docblocks |
| `util/export-import-db/{export,import}.js` | Database backup & restore | Hardcodes `PEARSON_ENV = 'production'` and **omits `BulkPayload`** collection |
| `util/wipe-db.md` | References DB `koa-server-dev` | Actual DBs are `pearson-server-{dev,prod,test}` |
