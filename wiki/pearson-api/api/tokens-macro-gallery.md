---
title: "pearson-api REST API: Tokens, Macro & Gallery"
scope: "pearson-api"
repos: ["pearson-api"]
source_files:
  - "pearson-api/src/controllers/rest-api/token/index.js"
  - "pearson-api/src/controllers/rest-api/token/controller.js"
  - "pearson-api/src/controllers/rest-api/macro/index.js"
  - "pearson-api/src/controllers/rest-api/macro/controller.js"
  - "pearson-api/src/controllers/rest-api/gallery/index.js"
  - "pearson-api/src/controllers/rest-api/gallery/controller.js"
tags: ["pearson-api", "rest-api", "token", "macro", "bulk-tokenization", "gallery"]
last_verified: "2026-12-16"
---

# REST API: Tokens, Macro & Gallery

Back to [REST API Reference Master Index](../rest-api-reference.md).

---

## `/token`

**Router:** `pearson-api/src/controllers/rest-api/token/index.js`
**Controller:** `pearson-api/src/controllers/rest-api/token/controller.js`

| Method & Path | Auth | Request | Response | Errors | Calls |
| --- | --- | --- | --- | --- | --- |
| `POST /token/tokenize-payload` | User | Body: `{ payloadId, address?, customData?, isNFT? }` | `200`: `{ success: true, txid }` | `401`, `422` | `useCases.token.tokenizePayload(payloadId, destAddr, customData, isNFT)` |
| `POST /token/user-tokens` | User | Body: `{ userId }` | `200`: `{ success: true, tokens }` | `401`, `422` | `useCases.user.getTokens(userId)` |
| `POST /token/project-tokens` | User | Body: `{ projectId }` | `200`: `{ success: true, tokens }` | `401`, `422` | `useCases.project.getTokens(projectId)` |
| `POST /token/export/project` | User | Body: `{ projectId, tokenId, slpAddress }` | `200`: `{ success: true, result }` (txid) | `401`, `422` | `useCases.project.exportToken(projectId, tokenId, slpAddress, ctx.state.user)` |
| `POST /token/export/user` | User | Body: `{ tokenId, slpAddress, qty? }` | `200`: `{ success: true, result }` (txid) | `401`, `422` | `useCases.user.exportToken(tokenId, slpAddress, qty, ctx.state.user)` |
| `POST /token/export/sharable` | User | Body: `{ tokenId, slpAddress, publicId }` | `200`: `{ success: true, result }` (txid) | `401`, `422` | `useCases.user.exportSharableToken({ tokenId, slpAddress, publicId, user })` |
| `POST /token/redeem` | User | Body: `{ tokenId }` | `200`: `{ success: true, result }` (burn txid) | `401`, `422` | `useCases.user.redeemToken(tokenId, ctx.state.user)` |
| `POST /token/data` | **Public** *(validator commented out in `token/index.js:127`)* | Body: `{ tokenIds: [string, ...] }` | `200`: `{ success: true, result: tokenData }` | `422` | `useCases.project.getTokenData(tokenIds)` |
| `POST /token/burn/project` | User | Body: `{ projectId, tokenId }` | `200`: `{ success: true, result }` | `401`, `422` | `useCases.project.burnAll(projectId, tokenId)` |
| `POST /token/burn/user` | User | Body: `{ tokenId }` | `200`: `{ success: true, result }` | `401`, `422` | `useCases.user.burnAll(tokenId, ctx.state.user)` |
| `GET /token/icon/:id` | User | Param: `id` (`tokenId`) | `200`: `{ success: true, result }` | `401`, `422` | `useCases.token.getTokenIcon(tokenId)` |
| `GET /token/info/:id` | User | Param: `id` (`tokenId`) | `200`: `{ success: true, result }` (Mongo `Token` doc) | `401`, `404`, `422` | `useCases.token.getTokenInfo(ctx.params.id)` |
| `GET /token/details/:id` | Public | Param: `id` (`tokenId`) | `200`: `{ success: true, result }` | `404`, `422` | `useCases.token.getTokenDetails(ctx.params.id)` |
| `POST /token/update/mutable` | User | Body: `{ tokenId, fileName?, customData? }` | `200`: `{ success: true, result }` | `401`, `422` | `useCases.token.updateTokenMutableData({ tokenId, fileName, customData, userId })` |
| `POST /token/sell` | User | Body: `{ tokenId, price, publicId?, maxCopiesToSell?, saleType? }` | `200`: `{ success: true, result }` | `401`, `422` | `useCases.token.sellToken(tokenId, price, user, publicId, maxCopiesToSell, saleType)` |
| `POST /token/sell/cancel` | User | Body: `{ tokenId }` *(apidoc mistakenly says `/token/sell/remove`)* | `200`: `{ success: true, result }` | `401`, `422` | `useCases.token.removeTokenForSale(tokenId, ctx.state.user)` |
| `POST /token/sort` | User | Body: `{ projectId \| publicId, tokens: [{ tokenId, sortNum }] }` (dense `0..n-1`, max 1000) | `200`: `{ success: true, updated: <number> }` | `401`, `403`, `422` | `useCases.token.sortTokens({ projectId, publicId, tokens, user })` |
| `POST /token/sort/order` | User | Body: `{ tokens: [tokenId, ...] }` (unique, max 1000) | `200`: `{ success: true, tokens: [{ tokenId, sortNum }] }` (`null` if unsorted) | `401`, `422` | `useCases.token.getSortOrder({ tokens, user })` |

---

## `/macro`

**Router:** `pearson-api/src/controllers/rest-api/macro/index.js`
**Controller:** `pearson-api/src/controllers/rest-api/macro/controller.js`

High-level orchestration endpoints combining multiple micro-operations (project funding, payload creation, encrypted JSON export, proof verification, NFT replication, marketplace purchase, and async bulk tokenization).

| Method & Path | Auth | Request | Response | Errors | Calls / Orchestration |
| --- | --- | --- | --- | --- | --- |
| `POST /macro/metadata` | User | Body: `{ metadata: { schemaVersion, projectId, owner, title?, ... }, encryptionFileName, ignoreEncryption? }` *(apidoc mistakenly says `POST /macro/payload`)* | `200`: `{ success: true, retrievalHash, memoTxID, metadataId }` | `401`, `422` | 1) `useCases.metadata.handleProjectFunds` 2) `metadataController.createMetadata` 3) waits `EXPORT_TIMEOUT` (`6000`ms; `100`ms in test) 4) `metadataController.exportJsonEncrypted` |
| `GET /macro/proof/:id` | User | Param: `id` (metadata `_id`) | `200`: `{ fileTxId, jsonTxId, sha256Hash, sha256Proof, metadata }` (`sha256Proof` is `false` if IPFS check fails) | `401`, `422` | `metadataController.getMetadata` + `hashController.sha256Proof` |
| `POST /macro/replicate` | **Public (BUG!)** *(router line 65 binds `this.macroRESTController.replicate` instead of `this.replicate`, bypassing `ensureUser`!)* | Body: `{ tokenId, destAddr? }` | `200`: `{ success: true, txid }` | `422` | Fetches original metadata, thumbnail metadata, IPFS files, mutable/immutable JSON from hardcoded `https://files.tokentiger.com/ipfs/view`; rejects if `immutableData.replicatedFrom` exists or `copies >= maxCopies`; recreates thumbnail + content macro metadata; mints copy with `replicatedFrom: tokenId`; increments `tokenInfo.copies` & updates original's mutable `marketData` |
| `POST /macro/buy` | User | Body: `{ tokenId, destAddr }` | `200`: `{ success: true, txid, price }` | `401`, `422` | Validates `onSale` & seller !== buyer & buyer credits >= price; if `saleType === 'original'`, calls `useCases.user.exportSharableToken` & sets `onSale = false`; else checks `remainingCopiesToSell`, calls `this.replicate(ctx)`, decrements `remainingCopiesToSell` (and removes listing at 0); debits buyer credits, credits seller credits, appends `marketData.history` |
| `POST /macro/payload/bulk` | User | Body: `{ items: [{ originalFileName, thumbnailFileName?, title?, metadata: { projectId, ... }, customData?, addToGallery?, destAddr? }] }` | `200`: `{ success: true, batchId, itemCount, status: 'queued' }` | `401`, `422` | `useCases.bulkPayload.createBulkPayload(items, user)` |
| `POST /macro/payload/bulk/:batchId/items` | User | Param: `batchId`; Body: `{ items: [...] }` | `200`: `{ success: true, batchId, itemCount, status: 'queued' }` | `401`, `403`, `404`, `422` | `useCases.bulkPayload.addItemsToBulkPayload(batchId, items, user)` |
| `GET /macro/payload/bulk/user/:userId` | User | Param: `userId` (must match JWT user); Query: `status?`, `projectId?` | `200`: `{ success: true, items, batches }` (`batches[]` has `queued/processing/completed/failed/itemCount` counts) | `401`, `403`, `422` | `useCases.bulkPayload.getUserBulkPayloads(userId, user, { status, projectId })` |
| `GET /macro/payload/bulk/:batchId` | User | Param: `batchId` | `200`: `{ success: true, batchId, items }` | `401`, `403`, `404`, `422` | `useCases.bulkPayload.getBulkPayloadBatch(batchId, user)` |

> **Route Ordering Note:** `GET /macro/payload/bulk/user/:userId` is mounted BEFORE `GET /macro/payload/bulk/:batchId` so `/user/:userId` is not captured as `:batchId`.

---

## `/gallery`

**Router:** `pearson-api/src/controllers/rest-api/gallery/index.js`
**Controller:** `pearson-api/src/controllers/rest-api/gallery/controller.js`

| Method & Path | Auth | Request | Response | Errors | Calls |
| --- | --- | --- | --- | --- | --- |
| `POST /gallery` | User | Body: `{ gallery: { description, tags?, category?, admins? } }` *(owner set from `ctx.state.user._id`)* | `200`: `{ success: true, gallery }` | `401`, `422` | `useCases.gallery.createGallery(galleryInput)` |
| `GET /gallery` | User | — | `200`: `{ success: true, galleries }` | `401`, `422` | `useCases.gallery.getGalleries()` |
| `GET /gallery/:id` | User | Param: `id` | `200`: `{ success: true, gallery }` | `401`, `404`, `422` | `useCases.gallery.getGallery(ctx.params)` |
| `PUT /gallery/:id` | User | Param: `id`; Body: `{ gallery: { ... } }` | `200`: `{ success: true, gallery }` | `401`, `404`, `422` | `getGallery` -> `useCases.gallery.updateGallery` |
| `DELETE /gallery/:id` | Admin | Param: `id` | `200`: `{ success: true }` | `401`, `404`, `422` | `getGallery` -> `useCases.gallery.deleteGallery` |
| `POST /gallery/nft/add` | User | Body: `{ tokenData: { tokenId, galleryId } }` *(sets `userId = ctx.state.user._id`)* | `200`: `{ success: true, gallery }` | `401`, `422` | `useCases.gallery.addTokenToGallery(inputData)` |
| `POST /gallery/nft/remove` | User | Body: `{ tokenData: { tokenId, galleryId } }` | `200`: `{ success: true, gallery }` | `401`, `422` | `useCases.gallery.removeTokenFromGallery(inputData)` |
