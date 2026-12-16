---
title: "pearson-api Use Cases & Business Logic"
scope: "pearson-api"
repos: ["pearson-api"]
source_files:
  - "pearson-api/src/use-cases/index.js"
  - "pearson-api/src/use-cases/user.js"
  - "pearson-api/src/use-cases/token-use-cases.js"
  - "pearson-api/src/use-cases/bulk-payload-use-cases.js"
  - "pearson-api/src/use-cases/metadata-use-cases.js"
  - "pearson-api/src/use-cases/gallery-use-cases.js"
  - "pearson-api/src/use-cases/project-use-cases.js"
  - "pearson-api/src/use-cases/ipfs.js"
  - "pearson-api/src/use-cases/openai-use-cases.js"
  - "pearson-api/src/use-cases/tos-use-cases.js"
  - "pearson-api/src/use-cases/token-sort-helper.js"
tags: ["pearson-api", "use-cases", "business-logic", "credits", "tokenization", "bulk-payload"]
last_verified: "2026-12-16"
---

# `pearson-api` Use Cases & Business Logic

All business orchestration lives in `pearson-api/src/use-cases/`, wired in `src/use-cases/index.js` (`UserUseCases`, `ProjectUseCases`, `MetadataUseCases`, `TokenUseCases`, `GalleryUseCases`, `OpenAIUseCases`, `ToSUseCases`, `IPFSUseCases`, `BulkPayloadUseCases`, plus `token-sort-helper.js`).

## Credit System Invariants

Credits gate tokenization, mutable updates, exports, and marketplace actions (`config/env/common.js`):

| Operation | Credit Change | Where Enforced |
| --- | --- | --- |
| New user signup (`POST /users`) | **`+3`** initial credits | `use-cases/user.js:83` |
| Free credit claim (`POST /users/credit/load`) | **`+1`** (`creditPerRequest`), 24h cooldown (`timeRequeriment`); `maxFreeCredit` cap is **commented out** | `use-cases/user.js:1011-1139` |
| Admin credit top-up (`POST /users/credit/add`) | **`+qty`** | `use-cases/user.js:1200-1227` |
| Single tokenization (`POST /token/tokenize-payload`) | **`-1`** (`tokenizationCreditCost`) | `use-cases/token-use-cases.js:87,248-261` |
| Bulk enqueue / append (`POST /macro/payload/bulk*`) | **`-1 * items.length`** reserved upfront; **`+1`** refunded per failed item | `use-cases/bulk-payload-use-cases.js:77-79,342-370,642-648` |
| Mutable data update (`POST /token/update/mutable`) | **`-0.1`** (`mutableUpdateCreditCost`) | `use-cases/token-use-cases.js:637,761-772` |
| Token export (user/project/sharable) | **`-0.1`** (`exportCreditCost`) | `use-cases/user.js:488,522`, `865,898`; `use-cases/project-use-cases.js:125,192` |
| List token for sale (`POST /token/sell`) | **`-1`** (`marketFee`) charged to seller upfront | `use-cases/token-use-cases.js:953-967` |
| Buy listed token (`POST /macro/buy`) | Buyer **`-price`**, Seller **`+price`** | `rest-api/macro/controller.js:481-545` |
| Burn / Redeem token | **`0`** credits (app wallet pays 4000 sats BCH fee) | `use-cases/user.js:542-645`, `use-cases/project-use-cases.js:269-348` |

> **Concurrency caveat:** All credit mutations use read-modify-write (`findOneAndUpdate({ _id }, { credit: creditData })`) rather than atomic `$inc`, so concurrent requests for the same user can race. Also note `totalCreditSpend` is initialized to `0` on the schema default but **never incremented** anywhere in code.

---

## 1. `UserUseCases` (`src/use-cases/user.js`)

- **`createUser(userObj)`**:
  1. Validates via `UserEntity.validate` (lowercases `email`), enforces `type = 'user'`, grants `credit.available = 3`, checks duplicate email.
  2. Generates 12-word BCH HD wallet via `adapters.bch.createWallet()` -> `user.mnemonic`.
  3. Checks `ShadowUsers` for matching email; if found, migrates `shadowUser.sharedPayloads` to `user.sharedPayloads`, removes the shadow user, and updates matching entries in `Metadata.sharedWith` (`isShadowUser = false`, `id = user._id`).
  4. Syncs user to `payment-api` (when `config.env !== 'test'`): `POST ${config.paymentApi}/users` with `{ pearsonId: user._id, email, password: user._id }`.
  5. Saves user (optionally bypassing email regex if `ignoreEmailCheck`), issues JWT via `user.generateToken()`, strips `password`.
- **`getAllUsers()` / `getUser({ id })`**: Queries `Users` with projection `'-password'`. **Warning:** Does NOT strip `mnemonic`, `emailVerificationCode`, or `nftSharedCollections[].wif`.
- **`updateUser(existingUser, newData)`**: Rejects `emailVerified`, `emailVerificationCode`, `credit`, `chatIdTimestamp`, and overwriting an existing `chatId`. First-time `chatId` sets `chatIdTimestamp = new Date()`. Note bug: `type` change checks `existingUser.type !== 'admin'` rather than caller's role.
- **`resetPassword(email)`**: Generates 10-char alphanumeric password, saves, emails plaintext password via `nodemailer`.
- **`share(share, user, ignoreEmailCheck)`**: Verifies `metadata.owner === user._id`, looks up target `User` by email, pushes `share.metadataId` to `userToShare.sharedPayloads`. *(Bug on line 402: checks `val === share.payloadId` instead of `share.metadataId`, so duplicate shares are not prevented.)*
- **`getTokens(userId)` / `getAddrs(mnemonic)`**: `getTokens` queries user's HD wallet via `adapters.wallet.getTokens(user.mnemonic)` *(does not apply `orderTokensBySortNum`)*. `getAddrs` derives `{ cashAddress, slpAddress }` via `minimal-slp-wallet`.
- **`exportToken` / `exportSharableToken` / `redeemToken` / `burnAll`**:
  - Each funds the target wallet with **4,000 sats** from the main app WIF (`adapters.bch.sendBch`), sleeps 2s, initializes `BchWallet`, then calls `sendTokens(output, 5.0)` or `burnAll(tokenId)`.
  - `redeemToken` first reads `slpMutableData.get.data(tokenId)` to extract `mutableData.payloadId`, burns the token, and pushes `metadataId` onto `user.downloads`.
- **Sharable Collections (`sharableProject`, `getSharableProjects`, `getSharableDataByUserPublicId`, `getSharableTokens`, `updateSharable`)**:
  - `sharableProject`: derives a dedicated HD keypair at `m/44'/145'/0'/${user.nextHDIndex}`, assigns a random 32-digit `publicId`, stores `{ hdIndex, bchAddress, slpAddress, wif, publicId, collectionLabel, isPublic, hidden: false, portraitUrl: '' }` in `user.nftSharedCollections`, increments `user.nextHDIndex`.
  - `getSharableProjects`: filters out `hidden === true` entries.
  - `getSharableDataByUserPublicId` (public) & `getSharableTokens` (auth): reject `hidden === true` with `401`, fetch wallet tokens via `wallet.getTokens(wif)`, and sort via `orderTokensBySortNum`. Public response returns `{ bchAddress, collectionLabel, about, portraitUrl, tokens }` (no `wif`).
  - `updateSharable`: forbids mutating `wif`, `slpAddress`, `bchAddress`, `hdIndex`; persists via `findOneAndUpdate` because Mongoose mixed-array mutations weren't detected by `user.save()`.
- **`loadFreeCredit({ client, user })`**: Accepts `client === 'telegram'` (requires `user.chatId`) or `client === 'token-tiger'` (requires `user.emailVerified || user.chatId`), enforces 24h cooldown since `lastFreeCreditLoad`, adds `1` credit.
- **Email verification**: `getEmailVerificationCode` generates a random 6-digit number (`100000–999999`), emails it, and saves `user.emailVerificationCode`. `validateEmailVerificationCode` compares `user.emailVerificationCode.toString() !== code` (caller must send a string!) and sets `user.emailVerified = true`.

---

## 2. `MetadataUseCases` (`src/use-cases/metadata-use-cases.js`)

Manages payload creation, encryption, IPFS upload, BCH Memo anchoring, project funding, zip download, and LibreOffice rendering.

- **`createMetadata(metadataObj, fileReference, ignoreEncryption = false, projectWif)`**:
  1. Validates via `MetadataEntity.validate`; sanitizes `fileReference` spaces -> `-`.
  2. Computes `ipfsOriginalHash` (`ipfsOnlyHash`) and `sha256Hash` (`files.getSha256Hash`).
  3. Derives 3 HD addresses from `project.meta.mnemonic` at `project.nextHDIndex`:
     - `address145` (`m/44'/145'/0'/${idx}`) -> `metadata.address`
     - `address245` (`m/44'/245'/0'/${idx}`) -> `metadata.slpAddress` (holds minted token)
     - `address345` (`m/44'/345'/0'/${idx}`) -> `metadata.mspAddress` (Mutable Data Address)
     Increments `project.nextHDIndex`.
  4. Builds & broadcasts a BCH Memo transaction anchoring `sha256` + `address245` funded by `projectWif` -> `metadata.fileTxId`.
  5. Converts `.doc`/`.docx`/`.txt`/`.json` to PDF via LibreOffice (`adapters.files.convertToPdf`).
  6. Creates unique folder (`uniqid(`${title}-`)`) in `files/` (if `ignoreEncryption`) or `encrypted-files/` (if encrypted). Copies file or AES-256-CBC encrypts with `project.ipfsEncryptionKey`.
  7. Uploads to IPFS (`adapters.ipfs.ipfsUpload`) -> `metadata.ipfsFileRetrievalHash`; detects MIME type via `file-type` -> `metadata.fileType`.
  8. If `metadata.isThumbnail || metadata.isPubliclyAvailable`: sleeps 5s -> pins via P2WDB using project mnemonic (`useP2WDB`) -> sleeps 5s -> fires background PSFFPP pin (`useHelia && usePSFFPP`).
  9. Forces `schemaVersion = 1`, saves `metadata` and `project`.
- **`handleProjectFunds({ projectId })` & `fundingQueue({ bchAddress })`**:
  - Instantiates project wallet from `project.meta.mnemonic`, checks balance vs `config.tokenCreationSatsThreshold` (`50000` sats).
  - If below threshold, queues a serialized top-up via `RetryQueue` (`fundingQueue` sleeps 3s then sends `50000` sats from main app WIF) to prevent `txn-mempool-conflict` under concurrent users.
- **`exportJsonEncrypted(metadataJson, projectId, projectWif)`**:
  - Writes `metadata-<uniqid>` JSON to `files/`, encrypts with `project.ipfsEncryptionKey`, uploads to IPFS (`retrievalHash`), encrypts `retrievalHash` with `project.bchEncryptionKey` (`hashEncrypted`), broadcasts a `6d02 PAYLOAD <hashEncrypted>` Memo tx using `projectWif` (`jsonTxId`), updates Mongo `Metadata`.
- **`downloadFiles({ metadataId, user })`**:
  - Downloads IPFS content (`wrapWithDirectory = true`), decrypts if `isEncrypted`, restores missing file extension from `metadata.meta.fileData[0]` (alphanumeric allowlist, ignores `unknow`/`unknown`), writes `Matter-Info.json` (`{ BCH_TXID, IPFS_HASH, FILE_NAME }`), zips folder to `files/<cid>.zip`, returns `{ sendPath, downloadName, matterInfo }`, records entry in `user.downloads`.
- **`showFiles({ id })`**: Downloads from IPFS, decrypts if needed, returns local path for `koa-send`.
- **`getMetadatasById(metadataIDs)`**: Batch Mongo query capped at **20 IDs**.
- **`changeIcon(payloadId, fileName)`**: Legacy icon updater. Uploads new icon, calls `p2wdb.pin(cid)`, updates thumbnail metadata, and if tokenized calls `adapters.tokens.updateMutableData(mspWif, payloadId, iconUrl)` — **broken**, because `adapters/tokens.js:updateMutableData` now expects `(mspWif, mutableDataObject)`!

---

## 3. `TokenUseCases` (`src/use-cases/token-use-cases.js`)

Implements PS007 v1.0.3 / PS002 SLP Type-1 (fungible) and Type-65 (NFT Group/Child) minting, mutable data updates, marketplace listings, and custom token sorting.

- **`tokenizePayload(payloadId, destAddr, customData = {}, _isNFT, options = {})`**:
  1. Loads `metadata`, `project`, `user`. Determines `isNFT = (project.tokensType === 65)` *(ignores `_isNFT` argument!)*. Checks `user.credit.available >= 1` unless `options.skipCreditCharge === true`.
  2. Builds PS007 v1.0.3 `immutableData` (`schema`, `payloadCid`, `createdTimestamp`, `createdBy`, `replicatedFrom`, `maxCopies`, `allowResale`, `issuerUrl`, `about`), writes `files/immutable-<id>.json`, uploads directory-wrapped `data.json` to local IPFS -> `immutableCid`.
  3. Sleeps 5s, initializes project `BchWallet`, sleeps 5s.
  4. If Type-65 (`isNFT`):
     - First NFT in project (`!project.tokenGroupId`): creates SLP Group token (`mintBatonVout: 2`, MDA = index-0 `address345`), persists `project.tokenGroupId`.
     - Subsequent NFTs: calls `slpMutableData.create.mintToken(project.tokenGroupId)` to mint a Type-128 group token to burn for the child NFT.
  5. Sleeps 5s, mints SLP token (`'nft'` or `'fungible'`) with `documentUrl: ipfs://${immutableCid}`, MDA `metadata.mspAddress`, sent to `destAddr || metadata.slpAddress` -> `txid`.
  6. Sleeps 2s, sends **2,000 sats** from project wallet to `metadata.mspAddress` (MDA), sleeps 2s.
  7. Builds PS007 `mutableData` (`tokenIcon` from thumbnail metadata CID via `config.gateway`, `fullSizedUrl`, `nsfw`, `userData`, `jsonLd`, `about`, `category`, `tags`, `mediaType`, `currentOwner`, `payloadId`, `payloadCid` only if `isPubliclyAvailable`, `marketData`), writes `files/mutable-<id>.json`, publishes CID to MDA via `adapters.tokens.updateMutableData(mdaWif, mutableData)` -> `{ mutableTxid, mutableCid }`.
  8. Updates `metadata.tokenizedIds`, `project.tokens` (only when `!destAddr`), creates `Token` Mongo doc (`inPinQueue: true`), deducts `1` credit (unless `skipCreditCharge`), records txid in `user.createdType65Tokens` or `user.createdType1Tokens`.
  9. Fires **non-awaited** background pinning: `pinCidsOnP2wdb` (if `useP2WDB`) and `pinCidsOnPSFFPP` (if `useHelia && usePSFFPP`, which sets `immutableDataCid`, `mutableDataCid`, `inPinQueue: false` on completion).
- **`updateTokenMutableData({ tokenId, fileName, customData, userId })`**:
  - Owner-only (`userId === metadata.owner`), costs `0.1` credit, requires `metadata.meta.filePreview` thumbnail doc and existing `tokenModel.mutableDataCid`.
  - If `fileName` supplied, uploads to IPFS & queues PSFFPP pin, updates thumbnail metadata.
  - Fetches current JSON from `${config.gateway}${tokenModel.mutableDataCid}/data.json`, merges `customData` and `tokenIcon`, sends 4,000 sats from main app WIF to MDA (`addr345`), writes new CID on-chain, sets `inPinQueue: true`, fires background `handleMutableDataPin` (which updates `mutableDataCid`, clears cached `tokenData: null`, sets `inPinQueue: false`).
- **`getTokenDetails(tokenId)`**: Public lookup returning `{ tokenInfo, immutableData, mutableData, metadata, thumbnailMetadata }` (returns `{}` if no `Token` doc; swallows IPFS gateway errors).
- **`sellToken` / `removeTokenForSale`**:
  - `sellToken`: validates `maxCopies` vs `copies` + `maxCopiesToSell` (for non-`'original'` sales), fetches `immutableData` from **hardcoded** `https://files.tokentiger.com/ipfs/view/${cid}/data.json`, enforces `allowResale !== false || createdBy === user._id`, deducts `config.marketFee` (`1` credit) from seller, sets `onSale = true` and `marketData` (`price`, `sellerId`, `saleType`, `publicId`, `maxCopiesToSell`, `remainingCopiesToSell`, `history`).
  - `removeTokenForSale`: verifies caller matches `marketData.sellerId` and sets `onSale = false`.
- **`sortTokens` / `getSortOrder` & `token-sort-helper.js`**:
  - `sortTokens` validates via `TokenEntity.validateSort` (dense `0..n-1`, max 1,000), verifies caller owns/manages `projectId` (checked against `project.projectManagers` / `user.projects` and membership in `project.tokens`) or `publicId` (checked against `user.nftSharedCollections` and live wallet tokens), then executes idempotent unordered `TokenModel.bulkWrite`.
  - `orderTokensBySortNum(tokens, TokenModel)` merges persisted `sortNum` onto wallet-derived token arrays, placing positioned tokens first and unpositioned (`null`) tokens after in original wallet order. *(Note: early-returns untouched if `tokens.length < 2`.)*

---

## 4. `BulkPayloadUseCases` (`src/use-cases/bulk-payload-use-cases.js`)

Two-phase async tokenization queue driven every **15 seconds** by `TimerControllers.processBulkQueue()`.

```mermaid
stateDiagram-v2
  [*] --> queued : POST /macro/payload/bulk\nor /:batchId/items\n(credits reserved)
  queued --> processing : Worker claims oldest row\nfor non-busy projectId
  processing --> completed : Thumbnail + Payload metadata\n+ SLP mint + optional inbox gallery
  processing --> failed : Any error\n(refunds 1 credit if !creditRefunded)
```

- **Enqueue (`createBulkPayload`)**: Max `config.maxBulkPayload` (`10`) items, verifies both `originalFileName` and `thumbnailFileName` exist in `files/`, reserves `items.length * 1` credit upfront, writes one `BulkPayload` row per item sharing `batchId = uniqid('batch-')`. *(Caveat: if a mid-loop `save()` fails, credits are refunded, but earlier saved rows are not removed.)*
- **Append (`addItemsToBulkPayload`)**: Owner-only, requires batch to have >= 1 non-`failed` row, enforces `existing + new <= 10` (failed rows count toward cap), clones `projectId`, `metadata`, `customData`, `addToGallery`, `destAddr` from oldest row (overriding only files, `title`, and `meta.fileData[0]`), cleans up inserted rows + refunds on write error.
- **Per-project serialization (`claimNextQueuedItem`)**: Queries `distinct('projectId', { status: 'processing' })` and atomically claims oldest `queued` row with `projectId: { $nin: busyProjectIds }`. Prevents BCH UTXO mempool conflicts on a project wallet. *(Caveat: `processingStartedAt` is written but never swept — a crash mid-job permanently strands that row and blocks its `projectId`.)*
- **Worker execution (`processClaimedItem`)**:
  1. Re-verifies files on disk -> calls `metadata.handleProjectFunds`.
  2. Writes thumbnail metadata (`ignoreEncryption = true`) + 6s `memoDelay` + `exportJsonEncrypted`.
  3. Writes payload metadata (`ignoreEncryption = true`, `filePreview = thumbnailId`) + 6s `memoDelay` + `exportJsonEncrypted`.
  4. Calls `token.tokenizePayload(..., { skipCreditCharge: true })`.
  5. If `addToGallery`, queries `Gallery.findOne({ description: /inbox/i })` and adds token *(if inbox gallery is missing, row is marked `failed` and refunded even though the token was already minted on-chain!)*.

---

## 5. Other Use Cases

| Use Case | File | Key Logic & Constraints |
| --- | --- | --- |
| `ProjectUseCases` | `project-use-cases.js` | `getTokens(projectId)` queries `listTokens` across every metadata's `slpAddress` in the project, applies `orderTokensBySortNum`, updates `project.tokens`. `exportToken`/`burnAll` scan metadata SLP addresses, derive `m/44'/245'/0'/${hdIndex}` WIF, fund with 4,000 sats from main WIF, send/burn (`exportToken` deducts `0.1` credit). `getTokenData(tokenIds)` (max 20) caches `wallet.getTokenData` indefinitely in `Token.tokenData` and attaches live `marketData`/`onSale`. `getPublicCollections()` scans all users for `isPublic && !hidden` sharable collections. |
| `GalleryUseCases` | `gallery-use-cases.js` | CRUD + `addTokenToGallery` (deduplicates `tokenId`, updates both `tokenIds[]` and `contributingUsers[]`) + `removeTokenFromGallery` *(note: no permission check yet on who may remove a token)*. |
| `IPFSUseCases` | `ipfs.js` | `pinFile(fileName)` uploads `files/<fileName>` to local IPFS AND calls `adapters.psffpp.uploadFile` (staging server). `PSFFPP(fileName)` checks `useHelia && usePSFFPP`, calls `pinFile`, then enqueues PSFFPP pin claim. |
| `OpenAIUseCases` | `openai-use-cases.js` | `generateImages({ prompt, n })` requests `256x256` images (`n` default 1, max 10). `downloadImage({ url })` proxies image download to `./files/studio-<uniqid>.png`. |
| `ToSUseCases` | `tos-use-cases.js` | Reads `./termsOfServices/version.json` (`"0.0.1"`) and serves `./termsOfServices/content.html`. |
