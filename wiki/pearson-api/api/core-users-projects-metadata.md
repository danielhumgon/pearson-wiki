---
title: "pearson-api REST API: Auth, Users, Shadow Users, Projects & Metadata"
scope: "pearson-api"
repos: ["pearson-api"]
source_files:
  - "pearson-api/src/controllers/rest-api/auth/index.js"
  - "pearson-api/src/controllers/rest-api/auth/controller.js"
  - "pearson-api/src/controllers/rest-api/users/index.js"
  - "pearson-api/src/controllers/rest-api/users/controller.js"
  - "pearson-api/src/controllers/rest-api/shadowUser/index.js"
  - "pearson-api/src/controllers/rest-api/shadowUser/controller.js"
  - "pearson-api/src/controllers/rest-api/project/index.js"
  - "pearson-api/src/controllers/rest-api/project/controller.js"
  - "pearson-api/src/controllers/rest-api/metadata/index.js"
  - "pearson-api/src/controllers/rest-api/metadata/controller.js"
tags: ["pearson-api", "rest-api", "auth", "users", "shadow-users", "projects", "metadata"]
last_verified: "2026-12-16"
---

# REST API: Auth, Users, Shadow Users, Projects & Metadata

Back to [REST API Reference Master Index](../rest-api-reference.md).

---

## `/auth`

**Router:** `pearson-api/src/controllers/rest-api/auth/index.js`
**Controller:** `pearson-api/src/controllers/rest-api/auth/controller.js`

| Method & Path | Auth | Request | Response | Errors | Calls |
| --- | --- | --- | --- | --- | --- |
| `POST /auth` | Public | Body: `{ email, password }` *(Passport local strategy uses `email` as `usernameField`; apidoc mistakenly says `username`)* | `200`: `{ token, user }` (`password` stripped via `delete response.password`) | `401` on invalid credentials or error | `adapters.passport.authUser`, `user.generateToken()` |
| `GET /auth/expiration` | Public (expects `Authorization: Bearer <jwt>`) | Header: `Authorization: Bearer <jwt>` | `200`: `{ exp, now }` (`now` is ISO string) | `500` on missing/invalid token | `adapters.jwtLib.getToken`, `adapters.jwtLib.getExpiration` |

---

## `/users`

**Router:** `pearson-api/src/controllers/rest-api/users/index.js`
**Controller:** `pearson-api/src/controllers/rest-api/users/controller.js`

| Method & Path | Auth | Request | Response | Errors | Calls |
| --- | --- | --- | --- | --- | --- |
| `POST /users` | Public | Body: `{ user: { email, password, name?, ignoreEmailCheck? } }` | `200`: `{ user, token }` | `422` (or `err.status`) | `useCases.user.createUser(userObj)` |
| `POST /users/share` | User | Body: `{ share: { payloadId, email, ..., ignoreEmailCheck? } }` | `200`: response from `useCases.user.share` | `422` | `useCases.user.share(share, user, ignoreEmailCheck)` |
| `GET /users` | User | — | `200`: `{ users: [...] }` | `422` | `useCases.user.getAllUsers()` |
| `GET /users/count` | Public | — | `200`: `{ success: true, users: <number> }` | `422` | `useCases.user.countUsers()` |
| `GET /users/:id` | User | Param: `id` (Mongo `_id`) | `200`: `{ user }` | `404` / `422` | `useCases.user.getUser(ctx.params)` |
| `PUT /users/:id` | TargetOrAdmin | Param: `id`; Body: `{ user: { ... } }` | `200`: `{ user }` | `401`, `404`, `422` | `getUser` -> `useCases.user.updateUser(existingUser, newData)` |
| `DELETE /users/:id` | TargetOrAdmin | Param: `id` | `200`: `{ success: true }` | `401`, `404`, `422` | `getUser` -> `useCases.user.deleteUser(user)` |
| `GET /users/resetpassword/:email` | Public | Param: `email` | `200`: `{ success: true }` or `{ success: false, msg }` *(returns 200 even on error!)* | Never throws HTTP error | `useCases.user.resetPassword(email)` |
| `GET /users/addr/:id` | User | Param: `id` | `200`: `{ success: true, addresses: { cashAddress, slpAddress } }` | `401`, `404`, `422` | `getUser` -> `useCases.user.getAddrs(mnemonic)` |
| `POST /users/share/nft/create` | User | Body: `{ sharableCollection: { collectionLabel, ... } }` | `200`: `{ success: true, user }` | `401`, `422` | `useCases.user.sharableProject(_user, sharable)` |
| `GET /users/share/nft/collections` | User | — (uses `ctx.state.user._id`) | `200`: `{ success: true, nftSharedCollections: [...] }` | `401`, `422` | `useCases.user.getSharableProjects(userId)` |
| `GET /users/share/nft/tokens/:publicId` | User | Param: `publicId` | `200`: `{ success: true, tokens: [...] }` | `401`, `422` | `useCases.user.getSharableTokens(userId, publicId)` |
| `GET /users/share/nft/:userId/:publicId` | Public | Params: `userId`, `publicId` | `200`: `{ ...result, success: true }` (includes `bchAddress`, `slpAddress`, `collectionLabel`, etc.) | `404` / `422` | `useCases.user.getSharableDataByUserPublicId(ctx.params)` |
| `POST /users/share/nft/update` | User | Body: `{ sharableCollection: { publicId, ... } }` | `200`: `{ success: true, result }` | `401`, `422` | `useCases.user.updateSharable(userId, sharable)` |
| `POST /users/credit/load` | User | Body: `{ credit: { client? } }` *(sets `credit.user = ctx.state.user`)* | `200`: `{ success: true, result }` | `401`, `422` | `useCases.user.loadFreeCredit(credit)` |
| `GET /users/email/verification` | User | — | `200`: `{ success: true }` | `401`, `422` | `useCases.user.getEmailVerificationCode({ user })` |
| `POST /users/email/verification` | User | Body: `{ code }` | `200`: `{ success: true, user: result }` | `401`, `422` | `useCases.user.validateEmailVerificationCode({ user, code })` |
| `POST /users/credit/add` | Admin | Body: `{ userId, qty }` | `200`: `{ success: true, credits: result }` | `401`, `422` | `useCases.user.addCredits({ userId, qty })` |

> **Security & Ordering Notes:**
> - `GET /users/count` is registered before `GET /users/:id` so `/count` is not captured as `:id`.
> - `GET /users/share/nft/collections` and `GET /users/share/nft/tokens/:publicId` are registered before `GET /users/share/nft/:userId/:publicId`.
> - `POST /users/credit/load` will throw a `TypeError` if `ctx.request.body.credit` is missing because the controller assigns `credit.user = user` directly.

---

## `/shadow-users`

**Router:** `pearson-api/src/controllers/rest-api/shadowUser/index.js`
**Controller:** `pearson-api/src/controllers/rest-api/shadowUser/controller.js`

Delegates directly to `adapters.shadowUserLib` (no use-case layer).

| Method & Path | Auth | Request | Response | Errors | Calls |
| --- | --- | --- | --- | --- | --- |
| `POST /shadow-users` | User | Body: `{ shadowUser: { email, sharedPayloads?, ignoreEmailCheck? } }` | `200`: `{ shadowUser }` | `401`, `422` | `adapters.shadowUserLib.createShadowUser(shadowUserObj, ignoreEmailCheck)` |
| `POST /shadow-users/share` | User | Body: `{ share: { email, payloadId, ..., ignoreEmailCheck? } }` | `200`: response from `shadowUserLib.share` | `401`, `422` | `adapters.shadowUserLib.share(share, user, ignoreEmailCheck)` |
| `GET /shadow-users` | User | — | `200`: `{ shadowUsers }` | `401`, `422` | `adapters.shadowUserLib.getShadowUsers()` |
| `GET /shadow-users/:id` | User | Param: `id` | `200`: `{ shadowUser }` | `401`, `404`, `422` | `adapters.shadowUserLib.getShadowUser(ctx.params)` |
| `PUT /shadow-users/:id` | User | Param: `id`; Body: `{ shadowUser: { ... } }` | `200`: `{ shadowUser }` | `401`, `404`, `422` | `getShadowUser` -> `adapters.shadowUserLib.updateShadowUser` |
| `DELETE /shadow-users/:id` | User *(not Admin!)* | Param: `id` | `200`: `{ success: true }` | `401`, `404`, `422` | `getShadowUser` -> `adapters.shadowUserLib.deleteShadowUser` |

---

## `/projects`

**Router:** `pearson-api/src/controllers/rest-api/project/index.js`
**Controller:** `pearson-api/src/controllers/rest-api/project/controller.js`

CRUD routes delegate directly to `adapters.projectLib`, while `/projects/public` uses `useCases.project`.

| Method & Path | Auth | Request | Response | Errors | Calls |
| --- | --- | --- | --- | --- | --- |
| `POST /projects` | User | Body: `{ project: { schemaVersion, projectLabel?, projectManagers?, tokensType?, tokenGroupId?, meta? } }` | `200`: `{ success: true, project }` | `401`, `422` | `adapters.projectLib.createProject(projectObj, user)` |
| `GET /projects` | User | — | `200`: `{ projects }` | `401`, `422` | `adapters.projectLib.getProjects()` |
| `GET /projects/public` | User | — | `200`: `{ success: true, publicCollections }` | `401`, `422` | `useCases.project.getPublicCollections()` |
| `GET /projects/:id` | User | Param: `id` | `200`: `{ project }` | `401`, `404`, `422` | `adapters.projectLib.getProject(ctx.params)` |
| `PUT /projects/:id` | User | Param: `id`; Body: `{ project: { ... } }` | `200`: `{ project }` | `401`, `404`, `422` | `getProject` -> `adapters.projectLib.updateProject` |
| `DELETE /projects/:id` | Admin | Param: `id` | `200`: `{ success: true }` | `401`, `404`, `422` | `getProject` -> `adapters.projectLib.deleteProject` |
| `GET /projects/ndas/:id` | User | Param: `id` (project `_id`) | `200`: `{ metadatas }` | `401`, `404`, `422` | `getProject` -> `adapters.projectLib.getMetadatasByNDA(ctx.params)` |

---

## `/metadatas`

**Router:** `pearson-api/src/controllers/rest-api/metadata/index.js`
**Controller:** `pearson-api/src/controllers/rest-api/metadata/controller.js`

*(Note: apidoc comments refer to `/payloads`, but the mounted Koa router prefix is `/metadatas`.)*

| Method & Path | Auth | Request | Response | Errors | Calls |
| --- | --- | --- | --- | --- | --- |
| `POST /metadatas` | User | Body: `{ metadata: { schemaVersion, projectId, owner, title?, ... }, encryptionFileName, ignoreEncryption?, projectWif? }` | `200`: `{ _id, success: true, IPFS_retrievalHash, txId, metadata }` | `401`, `422` | `useCases.metadata.createMetadata(metadataObj, fileName, ignoreEncrypt, projectWif)` |
| `POST /metadatas/byid` | User | Body: `{ metadataIds: [string, ...] }` | `200`: `{ metadatas }` | `401`, `422` | `useCases.metadata.getMetadatasById(metadataIDs)` |
| `GET /metadatas` | User | — | `200`: `{ metadatas }` | `401`, `422` | `useCases.metadata.getMetadatas()` |
| `GET /metadatas/check` | Public | — | `200`: `{ hasFunds: boolean }` | `422` | `useCases.metadata.checkFunds()` |
| `GET /metadatas/:id` | User | Param: `id` | `200`: `{ metadata }` | `401`, `404`, `422` | `useCases.metadata.getMetadata(ctx.params)` |
| `PUT /metadatas/:id` | User | Param: `id`; Body: `{ metadata: { ... } }` | `200`: `{ metadata }` | `401`, `404`, `422` | `getMetadata` -> `useCases.metadata.updateMetadata` |
| `DELETE /metadatas/:id` | Admin | Param: `id` | `200`: `{ success: true }` | `401`, `404`, `422` | `getMetadata` -> `useCases.metadata.deleteMetadata` |
| `GET /metadatas/byproject/:id` | User | Param: `id` (project `_id`) | `200`: `{ metadatas }` | `401`, `422` | `useCases.metadata.getMetadataByProjectId(ctx.params)` |
| `GET /metadatas/download/:id` | User | Param: `id` (metadata `_id`) | `200`: `application/zip` stream with `Content-Disposition: attachment; filename="<downloadName>"` | `401`, `422` | `useCases.metadata.downloadFiles({ metadataId, user })` + `koa-send` |
| `GET /metadatas/showFiles/:id` | User | Param: `id` (metadata `_id`) | `200`: streamed file via `koa-send` (Office docs converted to PDF via LibreOffice) | `401`, `422` | `useCases.metadata.showFiles(ctx.params)` + `koa-send` |
| `POST /metadatas/icon` | User | Body: `{ payloadId, fileName }` | `200`: `{ success: true, result }` | `401`, `422` | `useCases.metadata.changeIcon(payloadId, fileName)` |
| `GET /metadatas/icon/:id` | User | Param: `id` (payload `_id`) | `200`: `{ success: true, result }` | `401`, `422` | `useCases.metadata.getMetadataIcon(payloadId)` |
| `GET /metadatas/bytoken/:id` | User | Param: `id` (SLP `tokenId`) | `200`: `{ success: true, metadata }` | `401`, `404`, `422` | `useCases.metadata.getMetadataByTokenId(tokenId)` |

> **Internal-only controller method:** `MetadataController.exportJsonEncrypted(ctx)` is **not mounted as a route**; it is invoked directly by `MacroController.createMacroMetadata(ctx)` after a 6-second (`EXPORT_TIMEOUT`) mempool-conflict delay.
