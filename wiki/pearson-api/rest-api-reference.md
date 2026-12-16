---
title: "pearson-api REST API Reference (Master Index)"
scope: "pearson-api"
repos: ["pearson-api"]
source_files:
  - "pearson-api/src/controllers/rest-api/index.js"
  - "pearson-api/src/middleware/validators.js"
tags: ["pearson-api", "rest-api", "endpoints", "reference"]
last_verified: "2026-12-16"
---

# `pearson-api` REST API Reference

`pearson-api` mounts **17 REST route groups** totaling **102 endpoints** on `http://<host>:5001` (`pearson-api/src/controllers/rest-api/index.js`). Detailed parameter, payload, response, and error specs are split into three sub-pages so no endpoint is truncated:

1. **[Core: Auth, Users, Shadow Users, Projects & Metadata](./api/core-users-projects-metadata.md)** — `/auth`, `/users`, `/shadow-users`, `/projects`, `/metadatas` (46 endpoints)
2. **[Tokens, Macro & Gallery](./api/tokens-macro-gallery.md)** — `/token`, `/macro`, `/gallery` (33 endpoints)
3. **[Files, IPFS, Hash, OpenAI, ToS & Utilities](./api/files-ipfs-utilities.md)** — `/files`, `/ipfs`, `/hash`, `/openai`, `/tos`, `/chats`, `/lists`, `/contact`, `/logapi` (23 endpoints)

## Global Conventions

- **Auth Header:** `Authorization: Bearer <jwt>` parsed by `Validators.getToken()` (`pearson-api/src/middleware/validators.js`).
- **Auth Levels:**
  - `Public` — no JWT required.
  - `User` — `validators.ensureUser(ctx)` (valid JWT + existing `User` doc -> `ctx.state.user`).
  - `TargetOrAdmin` — `validators.ensureTargetUserOrAdmin(ctx)` (`ctx.state.user._id === ctx.params.id` or `type === 'admin'`).
  - `Admin` — `validators.ensureAdmin(ctx)` (`ctx.state.user.type === 'admin'`).
- **Default Error Status:** Most controllers define `handleError(ctx, err)` which throws `err.status` if present, otherwise **`422 Unprocessable Entity`** with `err.message`. Auth failures throw `401`.
- **Static Mounts (`bin/server.js`):** `GET /` serves `docs/` (apidoc HTML); `GET /logs` serves `config/logs/` (HTML log viewer).

## Master Endpoint Catalog (All 17 Route Groups / 102 Endpoints)

### `/auth` — [Details](./api/core-users-projects-metadata.md#auth)
| Method | Path | Auth | Handler | Purpose |
| --- | --- | --- | --- | --- |
| `POST` | `/auth` | Public | `auth/controller.js:authUser` | Email/password login -> `{ token, user }` |
| `GET` | `/auth/expiration` | Public (reads Bearer header) | `auth/controller.js:getExpirationDate` | Decode JWT expiration `{ exp, now }` |

### `/users` — [Details](./api/core-users-projects-metadata.md#users)
| Method | Path | Auth | Handler | Purpose |
| --- | --- | --- | --- | --- |
| `POST` | `/users` | Public | `users/controller.js:createUser` | Register new user -> `{ user, token }` |
| `POST` | `/users/share` | User | `users/controller.js:share` | Share payload with existing user |
| `GET` | `/users` | User | `users/controller.js:getUsers` | List all users |
| `GET` | `/users/count` | Public | `users/controller.js:countUsers` | Total registered user count |
| `GET` | `/users/:id` | User | `users/controller.js:getUser` | Fetch single user by `_id` |
| `PUT` | `/users/:id` | TargetOrAdmin | `users/controller.js:updateUser` | Update user profile / ToS / fields |
| `DELETE` | `/users/:id` | TargetOrAdmin | `users/controller.js:deleteUser` | Delete user account |
| `GET` | `/users/resetpassword/:email` | Public | `users/controller.js:resetPassword` | Generate & email reset password |
| `GET` | `/users/addr/:id` | User | `users/controller.js:getAddrs` | Derive BCH & SLP addresses from user mnemonic |
| `POST` | `/users/share/nft/create` | User | `users/controller.js:sharableProject` | Create public sharable NFT collection wallet |
| `GET` | `/users/share/nft/collections` | User | `users/controller.js:getSharableProjects` | List calling user's sharable collections |
| `GET` | `/users/share/nft/tokens/:publicId` | User | `users/controller.js:getSharableTokens` | Fetch tokens in caller's sharable collection |
| `GET` | `/users/share/nft/:userId/:publicId` | Public | `users/controller.js:getSharableDataByUserPublicId` | Public lookup of sharable collection address/data |
| `POST` | `/users/share/nft/update` | User | `users/controller.js:updateSharable` | Update sharable collection metadata |
| `POST` | `/users/credit/load` | User | `users/controller.js:loadFreeCredit` | Claim periodic free tokenization credits |
| `GET` | `/users/email/verification` | User | `users/controller.js:getEmailVerificationCode` | Send numeric email verification code |
| `POST` | `/users/email/verification` | User | `users/controller.js:validateEmailVerificationCode` | Verify email code |
| `POST` | `/users/credit/add` | Admin | `users/controller.js:addCredits` | Admin top-up of user credits (used by `payment-api` / admins) |

### `/shadow-users` — [Details](./api/core-users-projects-metadata.md#shadow-users)
| Method | Path | Auth | Handler | Purpose |
| --- | --- | --- | --- | --- |
| `POST` | `/shadow-users` | User | `shadowUser/controller.js:createShadowUser` | Create shadow user by email |
| `POST` | `/shadow-users/share` | User | `shadowUser/controller.js:share` | Share payload with unregistered email |
| `GET` | `/shadow-users` | User | `shadowUser/controller.js:getShadowUsers` | List all shadow users |
| `GET` | `/shadow-users/:id` | User | `shadowUser/controller.js:getShadowUser` | Get shadow user by `_id` |
| `PUT` | `/shadow-users/:id` | User | `shadowUser/controller.js:updateShadowUser` | Update shadow user |
| `DELETE` | `/shadow-users/:id` | User | `shadowUser/controller.js:deleteShadowUser` | Delete shadow user |

### `/projects` — [Details](./api/core-users-projects-metadata.md#projects)
| Method | Path | Auth | Handler | Purpose |
| --- | --- | --- | --- | --- |
| `POST` | `/projects` | User | `project/controller.js:createProject` | Create project / collection (with HD wallet & keys) |
| `GET` | `/projects` | User | `project/controller.js:getProjects` | List all projects |
| `GET` | `/projects/public` | User | `project/controller.js:getPublicCollections` | List all public sharable collections across users |
| `GET` | `/projects/:id` | User | `project/controller.js:getProject` | Get project by `_id` |
| `PUT` | `/projects/:id` | User | `project/controller.js:updateProject` | Update project |
| `DELETE` | `/projects/:id` | Admin | `project/controller.js:deleteProject` | Delete project |
| `GET` | `/projects/ndas/:id` | User | `project/controller.js:getMetadatasByNDA` | List NDA metadata IDs in project |

### `/metadatas` — [Details](./api/core-users-projects-metadata.md#metadatas)
| Method | Path | Auth | Handler | Purpose |
| --- | --- | --- | --- | --- |
| `POST` | `/metadatas` | User | `metadata/controller.js:createMetadata` | Create payload (encrypt/pin file + Memo tx) |
| `POST` | `/metadatas/byid` | User | `metadata/controller.js:getMetadatasById` | Batch lookup payloads by `metadataIds[]` |
| `GET` | `/metadatas` | User | `metadata/controller.js:getMetadatas` | List all metadata documents |
| `GET` | `/metadatas/check` | Public | `metadata/controller.js:checkFunds` | Check app BCH wallet funds |
| `GET` | `/metadatas/:id` | User | `metadata/controller.js:getMetadata` | Get metadata by `_id` |
| `PUT` | `/metadatas/:id` | User | `metadata/controller.js:updateMetadata` | Update metadata |
| `DELETE` | `/metadatas/:id` | Admin | `metadata/controller.js:deleteMetadata` | Delete metadata |
| `GET` | `/metadatas/byproject/:id` | User | `metadata/controller.js:getMetadataByProjectId` | List metadata belonging to project |
| `GET` | `/metadatas/download/:id` | User | `metadata/controller.js:downloadFiles` | Download payload bundle as `.zip` stream |
| `GET` | `/metadatas/showFiles/:id` | User | `metadata/controller.js:showFiles` | Stream/render file (converts docs via LibreOffice) |
| `POST` | `/metadatas/icon` | User | `metadata/controller.js:changeIcon` | Replace payload icon/thumbnail |
| `GET` | `/metadatas/icon/:id` | User | `metadata/controller.js:getMetadataIcon` | Get payload icon CID/path |
| `GET` | `/metadatas/bytoken/:id` | User | `metadata/controller.js:getMetadataByTokenId` | Find metadata linked to SLP `tokenId` |

### `/token` — [Details](./api/tokens-macro-gallery.md#token)
| Method | Path | Auth | Handler | Purpose |
| --- | --- | --- | --- | --- |
| `POST` | `/token/tokenize-payload` | User | `token/controller.js:tokenizePayload` | Mint SLP Type-1 / Type-65 token from payload |
| `POST` | `/token/user-tokens` | User | `token/controller.js:getTokens` | Fetch SLP tokens in user's wallet (sorted) |
| `POST` | `/token/project-tokens` | User | `token/controller.js:getProjectTokens` | Fetch SLP tokens in project wallet (sorted) |
| `POST` | `/token/export/project` | User | `token/controller.js:exportProjectToken` | Send token from project wallet to SLP addr |
| `POST` | `/token/export/user` | User | `token/controller.js:exportUserToken` | Send token from user wallet to SLP addr |
| `POST` | `/token/export/sharable` | User | `token/controller.js:exportSharableToken` | Send token from sharable collection wallet |
| `POST` | `/token/redeem` | User | `token/controller.js:redeemToken` | Redeem/burn user token |
| `POST` | `/token/data` | **Public** (validator commented out) | `token/controller.js:getTokenData` | Batch fetch SLP token mutable/immutable data |
| `POST` | `/token/burn/project` | User | `token/controller.js:burnProjectToken` | Burn all qty of token in project wallet |
| `POST` | `/token/burn/user` | User | `token/controller.js:burnUserToken` | Burn all qty of token in user wallet |
| `GET` | `/token/icon/:id` | User | `token/controller.js:getTokenIcon` | Resolve token icon |
| `GET` | `/token/info/:id` | User | `token/controller.js:getTokenInfo` | Fetch MongoDB `Token` record |
| `GET` | `/token/details/:id` | Public | `token/controller.js:getTokenDetails` | Public combined token details |
| `POST` | `/token/update/mutable` | User | `token/controller.js:updateTokenMutableData` | Update SLP mutable data JSON / image |
| `POST` | `/token/sell` | User | `token/controller.js:sellToken` | List token for sale in marketplace |
| `POST` | `/token/sell/cancel` | User | `token/controller.js:removeTokenForSale` | Cancel marketplace listing |
| `POST` | `/token/sort` | User | `token/controller.js:sortTokens` | Persist dense 0-based `sortNum` order |
| `POST` | `/token/sort/order` | User | `token/controller.js:getSortOrder` | Batch read persisted `sortNum` values |

### `/macro` — [Details](./api/tokens-macro-gallery.md#macro)
| Method | Path | Auth | Handler | Purpose |
| --- | --- | --- | --- | --- |
| `POST` | `/macro/metadata` | User | `macro/controller.js:createMacroMetadata` | Top-up project + create payload + export encrypted JSON |
| `GET` | `/macro/proof/:id` | User | `macro/controller.js:macroProof` | Verify SHA-256 & BCH Memo txids of payload |
| `POST` | `/macro/replicate` | **Public (bug: bypasses `this.replicate` wrapper!)** | `macro/controller.js:replicate` | Clone original NFT into a new copy |
| `POST` | `/macro/buy` | User | `macro/controller.js:macroBuyToken` | Purchase listed token (original or copy) with credits |
| `POST` | `/macro/payload/bulk` | User | `macro/controller.js:createBulkPayload` | Enqueue new bulk tokenization batch (up to `maxBulkPayload`) |
| `POST` | `/macro/payload/bulk/:batchId/items` | User | `macro/controller.js:addBulkPayloadItems` | Append jobs to existing open batch |
| `GET` | `/macro/payload/bulk/user/:userId` | User | `macro/controller.js:getUserBulkPayloads` | List user's bulk jobs + per-batch summary counts |
| `GET` | `/macro/payload/bulk/:batchId` | User | `macro/controller.js:getBulkPayloadBatch` | Poll status of all items in a batch |

### `/gallery` — [Details](./api/tokens-macro-gallery.md#gallery)
| Method | Path | Auth | Handler | Purpose |
| --- | --- | --- | --- | --- |
| `POST` | `/gallery` | User | `gallery/controller.js:createGallery` | Create public gallery |
| `GET` | `/gallery` | User | `gallery/controller.js:getGalleries` | List all galleries |
| `GET` | `/gallery/:id` | User | `gallery/controller.js:getGallery` | Get gallery by `_id` |
| `PUT` | `/gallery/:id` | User | `gallery/controller.js:updateGallery` | Update gallery |
| `DELETE` | `/gallery/:id` | Admin | `gallery/controller.js:deleteGallery` | Delete gallery |
| `POST` | `/gallery/nft/add` | User | `gallery/controller.js:addTokenToGallery` | Add token to gallery |
| `POST` | `/gallery/nft/remove` | User | `gallery/controller.js:removeTokenFromGallery` | Remove token from gallery |

### `/files`, `/ipfs`, `/hash`, `/openai`, `/tos`, `/chats`, `/lists`, `/contact`, `/logapi` — [Details](./api/files-ipfs-utilities.md)
| Group | Method | Path | Auth | Purpose |
| --- | --- | --- | --- | --- |
| `/files` | `POST` | `/files` | Public | Initiate TUS resumable upload |
| `/files` | `PATCH` | `/files/:id` | Public | Stream TUS upload chunks; renames to sanitized filename on complete |
| `/ipfs` | `POST` | `/ipfs/pin` | User | Pin uploaded file in `files/` to IPFS |
| `/ipfs` | `POST` | `/ipfs/psffpp` | User | Pin uploaded file via PSFFPP |
| `/hash` | `POST` | `/hash` | User | Compute IPFS CID hash of uploaded file |
| `/hash` | `GET` | `/hash/sha256/:id` | User | Fetch payload from IPFS & compute SHA-256 proof |
| `/openai` | `POST` | `/openai/generate` | User | Generate DALL-E images from prompt |
| `/openai` | `POST` | `/openai/download` | **Public** (validator commented out) | Download remote image URL & stream file |
| `/tos` | `GET` | `/tos/version` | User | Return current ToS version from `termsOfServices/version.json` |
| `/tos` | `GET` | `/tos/content` | User | Stream `termsOfServices/content.html` |
| `/chats` | `POST/GET/GET:id/PUT:id/DELETE:id` | `/chats`, `/chats/:id` | User (`DELETE`: Admin) | CRUD for payload/project chat logs |
| `/lists` | `POST/GET/GET:id/PUT:id/DELETE:id` | `/lists`, `/lists/:id` | User (`DELETE`: Admin) | CRUD for payload+agreement lists (`POST` ignores input!) |
| `/contact` | `POST` | `/contact/email` | Public | Send custom email via nodemailer |
| `/contact` | `POST` | `/contact/us` | Public | Send contact-us message to `config.contactUs` |
| `/logapi` | `POST` | `/logapi` | Password in body (`config.logPass`) | Read parsed Winston log files |
