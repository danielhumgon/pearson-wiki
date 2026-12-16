---
title: "pearson-api Adapters & External Integrations"
scope: "pearson-api"
repos: ["pearson-api"]
source_files:
  - "pearson-api/src/adapters/index.js"
  - "pearson-api/src/adapters/bch.js"
  - "pearson-api/src/adapters/wallet.js"
  - "pearson-api/src/adapters/tokens.js"
  - "pearson-api/src/adapters/memo.js"
  - "pearson-api/src/adapters/fullstack.js"
  - "pearson-api/src/adapters/ipfs.js"
  - "pearson-api/src/adapters/helia/index.js"
  - "pearson-api/src/adapters/helia/helia.mjs"
  - "pearson-api/src/adapters/helia/ipfs-coord.mjs"
  - "pearson-api/src/adapters/psffpp.js"
  - "pearson-api/src/adapters/p2wdb.js"
  - "pearson-api/src/adapters/pin-queue.js"
  - "pearson-api/src/adapters/web3.storage.js"
  - "pearson-api/src/adapters/tus-node-server.js"
  - "pearson-api/src/adapters/files.js"
  - "pearson-api/src/adapters/encryption.js"
  - "pearson-api/src/adapters/encryption-data.js"
  - "pearson-api/src/adapters/zip.js"
  - "pearson-api/src/adapters/hash.js"
  - "pearson-api/src/adapters/payment.js"
  - "pearson-api/src/adapters/openai.js"
  - "pearson-api/src/adapters/nodemailer.js"
  - "pearson-api/src/adapters/contact.js"
  - "pearson-api/src/adapters/passport.js"
  - "pearson-api/src/adapters/jwt.js"
  - "pearson-api/src/adapters/admin.js"
  - "pearson-api/src/adapters/project.js"
  - "pearson-api/src/adapters/shadow-user.js"
  - "pearson-api/src/adapters/sweep.js"
  - "pearson-api/src/adapters/logapi.js"
  - "pearson-api/src/adapters/json-files.js"
tags: ["pearson-api", "adapters", "ipfs", "helia", "psffpp", "p2wdb", "bch", "slp", "tus", "encryption"]
last_verified: "2026-12-16"
---

# `pearson-api` Adapters & External Integrations

`pearson-api/src/adapters/index.js` instantiates and wires ~30 adapter classes isolating blockchain, IPFS, pinning, file I/O, cryptography, email, AI, payments, and database access.

## BCH, SLP & Wallet Adapters

| Adapter | File | Key Libraries | Responsibilities & Implementation Details |
| --- | --- | --- | --- |
| `BCH` | `adapters/bch.js` | `@psf/bch-js` | Configured with `config.fullstackServer` & `config.fullstackAuthPass`. Generates 128-bit BIP39 wallets (`createWallet`, **bug: mutates module-level `walletInfo` singleton!**); derives `m/44'/145'/0'/${idx}`, `m/44'/245'/0'/${idx}`, `m/44'/345'/0'/${idx}` addresses & WIFs (`getDerivateAddress`, `getDerivateWIF`, `createDerivateWallet`); reads `Electrumx.utxo` biggest UTXO (`getWIFBalance`); builds single-UTXO `sendBch(receiver, amountSat)` from `config.WIF` (hardcoded `546` sat fee, requires `remainder >= 1000`); broadcasts raw tx hex (`broadcastTransaction`, 50ms delay); decodes OP_RETURN vout 1 (`readOpReturn`). |
| `Wallet` | `adapters/wallet.js` | `minimal-slp-wallet`, `collect.js` | `getTokens(mnemonicOrWif)` aggregates `type1.tokens`, `group.tokens`, and `nft.tokens` UTXOs into unique `{ tokenId, ticker, qty }`. `sendBch(mnemonic, receiver, amountSat)` sends BCH from a project/user wallet. |
| `Tokens` | `adapters/tokens.js` | `slp-mutable-data`, `@psf/bch-js`, `minimal-slp-wallet`, `axios` | `updateMutableData(mspWif, mutabledata)` uploads JSON to local IPFS (`ipfsUploadObject`), writes `ipfs://<cid>` OP_RETURN using `slpMutableData.data.writeCIDToOpReturn`, broadcasts via `bchjs`, returns `{ mutableTxid, mutableCid }`. Also provides `uploadImmutableData`, `getMutableData(url)` (plain `axios.get`), `getTokenData(tokenId)`. |
| `MEMO` | `adapters/memo.js` | `@psf/bch-js` | `buildTransaction({ hash, slpAddress?, WIF })`: sleeps 2s, picks biggest UTXO on `WIF`. If `slpAddress` is given (file anchor): outputs `546` sats to `slpAddress` + `OP_RETURN JSON({ mspAddress: slpAddress, sha256: hash })` + change. Otherwise (JSON metadata anchor): outputs change + `OP_RETURN 0x6d02 "PAYLOAD <hash>"` (Memo.cash post protocol). |
| `FullStack` | `adapters/fullstack.js` | `jwt-bch-lib` | Fetches/renews FullStack.cash JWTs into `process.env.BCHJSTOKEN`. **Currently bypassed:** `adapters/index.js` comments out `getJwt()` and the hourly renewal interval, using `fullstackAuthPass` directly instead. |

## IPFS & Pinning Adapters

`adapters/index.js` selects the active IPFS node at construction and in `renewBchJS()`:
- **`USE_HELIA` truthy** -> `HeliaIPFS` (`src/adapters/helia/index.js`)
- **`USE_HELIA` falsy (default)** -> `IPFSJS` (`src/adapters/ipfs.js`)

| Adapter | File(s) | Responsibilities & Details |
| --- | --- | --- |
| `HeliaIPFS` | `adapters/helia/index.js`, `helia.mjs`, `ipfs-coord.mjs` | ESM Helia 2.1 + libp2p 1.2 node backed by `./helia/blockstore` (`blockstore-fs`) & `./helia/datastore` (`datastore-fs`). Listens on TCP `4001`, WS `4002`, `/webrtc` using `noise`, `yamux`, `gossipsub`, `identify`. Starts `helia-coord` (`IpfsCoordAdapter`) advertising `config.announceJsonLd`. Implements `connectToPinP2WDBSrvc()`, `connectToPinPSFFPPSrvc()`, `ipfsUpload()` (`wrapWithDirectory: true`, CIDv1), `ipfsUploadObject()` (directory wrapping `data.json`), `ipfsOnlyHash()`, `getContent(CID, wrapInFolder)`. **Quirk:** `getContent` always writes to `files/` (never `encrypted-files/`). |
| `IPFSJS` | `adapters/ipfs.js` | Legacy `ipfs` 0.54.2 node using `./ipfs-config/node` (Swarm `4002`/`4003`, API `5101`, Gateway `8085`). Implements `connectToPinSrvc()`, `ipfsUpload()`, `ipfsUploadObject()` (`/wrapper/data.json`), `getContent()` (respects `isEncrypted` folder), `ipfsOnlyHash()`, `startGateway()`. **Quirk:** Lacks `connectToPinP2WDBSrvc()` and `connectToPinPSFFPPSrvc()`, causing `TimerControllers` to log errors every 2 minutes when `USE_HELIA` is false. |
| `PSFFPPAdapter` | `adapters/psffpp.js` | Pays PSFFPP pin claims from `config.psffppWIF`. Serialized via `RetryQueue({ retryPeriod: 20000 })`. `pin({ path, fileName, cid })` calculates file size in MB with a `+5%` buffer, uploads multipart `file` (max 150MB) to `${config.ipfsStageServer}/ipfs/upload`, dynamically imports ESM `psffpp`, and calls `psffpp.createPinClaim({ cid, filename, fileSizeInMegabytes })` -> `{ pobTxid, claimTxid }`. |
| `P2WDBAdapter` | `adapters/p2wdb.js` | Wraps `p2wdb` (`Pin`, `Write`) against hardcoded `https://pearson-p2wdb.fullstackcash.nl` (`appId: 'pearson-api'`). Supports `pin(CID)` (app WIF), `pinWithCustomWallet(cid, mnemonic)` (project wallet), `writeJson`, `writeAndPinJson`. |
| `PinQueue` | `adapters/pin-queue.js` | Dedicated P2WDB pinning queue backed by `config.pinQueueWif` + `RetryQueue` to serialize pinning txs without causing mempool conflicts. `initWallet()` runs at server startup; `checkBalance()` tops up from main app WIF if below `piningServiceThreshold` (`100000` sats) *(note: `checkBalance()` is not called automatically by `pinData`)*. |
| `Web3StorageAdapter` | `adapters/web3.storage.js` | **DEPRECATED** (`web3.storage` v4 legacy API). Not wired into `adapters/index.js`. |

## File Handling, Encryption & Hashing Adapters

| Adapter | File | Responsibilities & Security Details |
| --- | --- | --- |
| `TUS` | `adapters/tus-node-server.js` | Wraps module-level singleton `new tus.Server()` with `tus.FileStore({ path: '/files' })` and `parseMetadataString()` (base64 key/value decoder). |
| `Files` | `adapters/files.js` | Local `files/` operations: `fileExists`, `deleteFile`, `makeDir`, `moveFile` (actually `fs.copyFile` — keeps original in `files/`!), `getSha256Hash` (`sha256-file`), `getFileType` (dynamic ESM `file-type`), and `convertToPdf` (`libreoffice-convert` for `.doc`, `.docx`, `.txt`, `.json`). |
| `Encryption` | `adapters/encryption.js` | File encryption between `files/` and `encrypted-files/` using `aes-256-cbc`, key derived via `crypto.scryptSync(pass, 'salt', 32)`, **hardcoded static IV `'abcdefghijklmnop'`** and static salt `'salt'`. Reads entire file into RAM (`readFileSync`). **Bug:** `encryptFiles`/`decryptFiles` resolve the Promise as soon as the *first* file completes inside `fileNames.map(async ...)`. |
| `EncryptionData` | `adapters/encryption-data.js` | String encryption for BCH OP_RETURN IPFS hashes (`exportJsonEncrypted`) using `aes-256-cbc`, key = MD5 hex digest of password, **hardcoded static IV `'abcdefghijklmnop'`**. |
| `ZIP` | `adapters/zip.js` | Zips `files/<inputName>` -> `files/<outputName>.zip` via `zip-folder`. |
| `HashLib` | `adapters/hash.js` | `getHash(fileName)` computes CIDv1 via `ipfsOnlyHash`. `sha256Proof({ id })` downloads payload from IPFS, decrypts if encrypted, and returns SHA-256. **Quirk:** Instantiates its own legacy `new IPFS()` directly instead of using the injected `adapters.ipfs` (breaks if using Helia!). |
| `JsonFiles` | `adapters/json-files.js` | Promise wrappers around `fs.writeFile` / `fs.readFile` for JSON files. |

## Auth, External Services & Legacy Domain Adapters

| Adapter | File | Responsibilities & Details |
| --- | --- | --- |
| `Passport` | `adapters/passport.js` | Lowercases `ctx.request.body.email` and runs `passport.authenticate('local')` (defined in `config/passport.js`). |
| `JwtUtils` | `adapters/jwt.js` | Signs JWTs `{ id: user.id, apiLevel, rateLimit }` with `config.token` (`expiresIn: '24 hours'`), decodes/verifies tokens, computes ISO expiration (`getExpiration`), parses `Authorization: Bearer <token>`. |
| `Admin` | `adapters/admin.js` | Test/ops helper creating/rotating `system@system.com` admin account via `POST /users` + direct Mongoose `type = 'admin'`, persisting credentials to `config/system-user-${config.env}.json`. |
| `PaymentApi` | `adapters/payment.js` | HTTP client (`axios`) to `config.paymentApi` (`http://localhost:5020`). Currently implements `createUser({ pearsonId, email, password })` -> `POST ${apiURL}/users`. |
| `OpenAIAdapter` | `adapters/openai.js` | Uses `openai` v4 SDK (`config.openaiJWT`) for `images.generate({ prompt, n })` (`1 <= n <= 10`). `downloadImage(url)` streams any URL via `axios.get` to `./files/studio-<uniqid>.png` (**SSRF risk**, unauthenticated route). |
| `NodeMailer` | `adapters/nodemailer.js` | SMTP transport on `config.emailServer:587` (`secure: false`). Renders HTML emails (hardcoded `LaunchpadIP.net` links/branding in `sendEmail()`). |
| `ContactLib` | `adapters/contact.js` | **Sets `process.env.NODE_TLS_REJECT_UNAUTHORIZED = '0'` at import time!** Validates and sends payload sharing emails (`sendEmail`) and contact-us emails to `config.contactUs` (`contactUs`). |
| `ProjectLib` | `adapters/project.js` | Legacy domain adapter serving `/projects` CRUD directly. `createProject` generates 20-char random `bchEncryptionKey` & `ipfsEncryptionKey`, creates HD wallet, links user & project. `getProjects`/`getProject` strip `-ipfsEncryptionKey`, `-bchEncryptionKey`, `-meta.mnemonic`; `getProjects` calls `applyTokenSortOrder()` so initial grid placeholders match `Token.sortNum`. **Bug in `updateProject`:** `existingProject` comes from `getProject` (which stripped `meta.mnemonic`), so updating `meta` can overwrite `mnemonic` with `undefined`! |
| `ShadowUserLib` | `adapters/shadow-user.js` | Legacy domain adapter serving `/shadow-users` CRUD and `POST /shadow-users/share`. |
| `Sweep` | `adapters/sweep.js` | `shadowUserSweep(daysLimit = 30)` deletes `ShadowUser` documents older than 30 days (invoked every 24h in `bin/server.js`). |
| `LogsApi` | `adapters/logapi.js` | Checks plaintext `password === config.logPass`, reads today's `logs/koa-${env}-YYYY-MM-DD.log` via `line-reader`, sorts newest-first, returns top 100 JSON entries. |
| `LocalDB` | `adapters/localdb/index.js` | Exports all 9 Mongoose models (see [Data Models](./data-models.md)). |
| `Wlogger` | `adapters/wlogger/` | Daily-rotating Winston JSON file logger (`verbose`) + console logger (`info`). |
