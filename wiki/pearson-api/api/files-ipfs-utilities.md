---
title: "pearson-api REST API: Files, IPFS, Hash, OpenAI, ToS & Utilities"
scope: "pearson-api"
repos: ["pearson-api"]
source_files:
  - "pearson-api/src/controllers/rest-api/files/index.js"
  - "pearson-api/src/controllers/rest-api/files/controller.js"
  - "pearson-api/src/controllers/rest-api/ipfs/index.js"
  - "pearson-api/src/controllers/rest-api/ipfs/controller.js"
  - "pearson-api/src/controllers/rest-api/hash/index.js"
  - "pearson-api/src/controllers/rest-api/hash/controller.js"
  - "pearson-api/src/controllers/rest-api/openai/index.js"
  - "pearson-api/src/controllers/rest-api/openai/controller.js"
  - "pearson-api/src/controllers/rest-api/tos/index.js"
  - "pearson-api/src/controllers/rest-api/tos/controller.js"
  - "pearson-api/src/controllers/rest-api/chat/index.js"
  - "pearson-api/src/controllers/rest-api/chat/controller.js"
  - "pearson-api/src/controllers/rest-api/list/index.js"
  - "pearson-api/src/controllers/rest-api/list/controller.js"
  - "pearson-api/src/controllers/rest-api/contact/index.js"
  - "pearson-api/src/controllers/rest-api/contact/controller.js"
  - "pearson-api/src/controllers/rest-api/logapi/index.js"
  - "pearson-api/src/controllers/rest-api/logapi/controller.js"
tags: ["pearson-api", "rest-api", "files", "tus", "ipfs", "hash", "openai", "tos", "chats", "lists", "contact", "logapi"]
last_verified: "2026-12-16"
---

# REST API: Files, IPFS, Hash, OpenAI, ToS & Utilities

Back to [REST API Reference Master Index](../rest-api-reference.md).

---

## `/files` (TUS Resumable Upload)

**Router:** `pearson-api/src/controllers/rest-api/files/index.js`
**Controller:** `pearson-api/src/controllers/rest-api/files/controller.js`

| Method & Path | Auth | Request | Response | Errors | Behavior |
| --- | --- | --- | --- | --- | --- |
| `POST /files` | Public | Standard TUS v1.0.0 creation headers (`Tus-Resumable`, `Upload-Length`, `Upload-Metadata` containing base64 `filename`) | TUS `201 Created` with `Location` header | `500` if `tusServer` unavailable | Hands `ctx.req`/`ctx.res` directly to `tus-node-server` |
| `PATCH /files/:id` | Public | Standard TUS chunk upload (`Upload-Offset`, `Content-Type: application/offset+octet-stream`) | TUS `204 No Content` with updated `Upload-Offset` | `500` | On `EVENT_UPLOAD_COMPLETE`, decodes `upload_metadata.filename`, replaces whitespace with `-` (`/\s+/g`), and runs `fs.renameSync('files/<id>', 'files/<sanitizedName>')` |

> **Important filename behavior:** Subsequent endpoints (`/macro/metadata`, `/macro/payload/bulk`, `/metadatas`, `/ipfs/*`, `/hash`, `/token/update/mutable`) reference the file by this **space-to-hyphen sanitized filename** inside `pearson-api/files/`. Also note `addFile` attaches a new `EVENT_UPLOAD_COMPLETE` listener on `tusServer` per request (potential listener accumulation if `tusServer` is a singleton).

---

## `/ipfs`

**Router:** `pearson-api/src/controllers/rest-api/ipfs/index.js`
**Controller:** `pearson-api/src/controllers/rest-api/ipfs/controller.js`

| Method & Path | Auth | Request | Response | Errors | Calls |
| --- | --- | --- | --- | --- | --- |
| `POST /ipfs/pin` | User | Body: `{ fileName }` (file in `files/`) | `200`: `{ success: true, cid }` | `401`, `422` | `useCases.ipfs.pinFile(fileName)` |
| `POST /ipfs/psffpp` | User | Body: `{ fileName }` (file in `files/`) | `200`: `{ success: true, cid }` | `401`, `422` | `useCases.ipfs.PSFFPP(fileName)` |

---

## `/hash`

**Router:** `pearson-api/src/controllers/rest-api/hash/index.js`
**Controller:** `pearson-api/src/controllers/rest-api/hash/controller.js`

Delegates directly to `adapters.hashLib`.

| Method & Path | Auth | Request | Response | Errors | Calls |
| --- | --- | --- | --- | --- | --- |
| `POST /hash` | User | Body: `{ fileName }` (TUS-uploaded filename in `files/`) | `200`: `{ success: true, hash }` (IPFS hash) | `401`, `422` | `adapters.hashLib.getHash(fileName)` |
| `GET /hash/sha256/:id` | User | Param: `id` (metadata `_id`) | `200`: `{ success: true, sha256 }` | `401`, `422` | `adapters.hashLib.sha256Proof(ctx.params)` |

---

## `/openai`

**Router:** `pearson-api/src/controllers/rest-api/openai/index.js`
**Controller:** `pearson-api/src/controllers/rest-api/openai/controller.js`

| Method & Path | Auth | Request | Response | Errors | Calls |
| --- | --- | --- | --- | --- | --- |
| `POST /openai/generate` | User | Body: `{ openai: { prompt, ... } }` | `200`: OpenAI response (`{ data: [{ url }] }` or adapter result) | `401`, `422` | `useCases.openai.generateImages(requestInput)` |
| `POST /openai/download` | **Public** *(validator commented out in `openai/index.js:66`)* | Body: `{ openai: { url } }` | `200`: image file streamed via `koa-send` | `422` | `useCases.openai.downloadImage(requestInput)` + `koa-send` |

---

## `/tos`

**Router:** `pearson-api/src/controllers/rest-api/tos/index.js`
**Controller:** `pearson-api/src/controllers/rest-api/tos/controller.js`

| Method & Path | Auth | Request | Response | Errors | Calls |
| --- | --- | --- | --- | --- | --- |
| `GET /tos/version` | User | — | `200`: `{ version }` (currently `"0.0.1"` from `termsOfServices/version.json`) | `401`, `422` | `useCases.tos.getVersion()` |
| `GET /tos/content` | User | — | `200`: HTML file streamed via `koa-send` (`termsOfServices/content.html`) | `401`, `422` | `useCases.tos.getContent()` + `koa-send` |

---

## `/chats`

**Router:** `pearson-api/src/controllers/rest-api/chat/index.js`
**Controller:** `pearson-api/src/controllers/rest-api/chat/controller.js`

Direct Mongoose CRUD against `adapters.localdb.Chat`.

| Method & Path | Auth | Request | Response | Errors |
| --- | --- | --- | --- | --- |
| `POST /chats` | User | Body: `{ chat: { schemaVersion (number, required), projectId?, payloadId?, users?, usersToNotify?, logsFull?, logsRecent? } }` | `200`: `{ success: true, chat }` | `401`, `422` |
| `GET /chats` | User | — | `200`: `{ chats }` | `401`, `404` |
| `GET /chats/:id` | User | Param: `id` | `200`: `{ chat }` | `401`, `404`, `500` |
| `PUT /chats/:id` | User | Param: `id`; Body: `{ chat: { ... } }` | `200`: `{ chat }` | `401`, `404`, `422` |
| `DELETE /chats/:id` | Admin | Param: `id` | `200`: `{ success: true }` | `401`, `404`, `422` |

---

## `/lists`

**Router:** `pearson-api/src/controllers/rest-api/list/index.js`
**Controller:** `pearson-api/src/controllers/rest-api/list/controller.js`

Direct Mongoose CRUD against `adapters.localdb.List`.

| Method & Path | Auth | Request | Response | Errors | Notes |
| --- | --- | --- | --- | --- | --- |
| `POST /lists` | User | Body: `{ list: { payloads: [non-empty array], agreements?: [array] } }` | `200`: `{ success: true, list }` | `401`, `422` | **Bug (`list/controller.js:75`):** instantiates `new this.List()` without passing `_list`, saving an empty list document! |
| `GET /lists` | User | — | `200`: `{ lists }` | `401`, `404` | Returns all lists |
| `GET /lists/:id` | User | Param: `id` | `200`: `{ list }` | `401`, `404`, `500` | — |
| `PUT /lists/:id` | User | Param: `id`; Body: `{ list: { payloads: [non-empty array], agreements?: [array] } }` | `200`: `{ list }` | `401`, `404`, `422` | Applies `Object.assign(list, listObj)` and saves |
| `DELETE /lists/:id` | Admin | Param: `id` | `200`: `{ success: true }` | `401`, `404`, `422` | — |

---

## `/contact`

**Router:** `pearson-api/src/controllers/rest-api/contact/index.js`
**Controller:** `pearson-api/src/controllers/rest-api/contact/controller.js`

> **Global side-effect warning:** Importing `contact/controller.js` executes `process.env.NODE_TLS_REJECT_UNAUTHORIZED = '0'` at module top level, disabling TLS certificate verification across the entire Node.js process!

| Method & Path | Auth | Request | Response | Errors | Calls |
| --- | --- | --- | --- | --- | --- |
| `POST /contact/email` | Public | Body: `{ obj: { email, formMessage, ... } }` | `200`: `{ success: true }` | `422` | `adapters.contactLib.sendEmail(emailObj)` |
| `POST /contact/us` | Public | Body: `{ email, formMessage, ... }` (entire `ctx.request.body`) | `200`: `{ success: true }` | `422` | `adapters.contactLib.contactUs(data)` |

---

## `/logapi`

**Router:** `pearson-api/src/controllers/rest-api/logapi/index.js`
**Controller:** `pearson-api/src/controllers/rest-api/logapi/controller.js`

| Method & Path | Auth | Request | Response | Errors | Calls |
| --- | --- | --- | --- | --- | --- |
| `POST /logapi` | Body password (`config.logPass`) | Body: `{ password }` | `200`: `{ success, data }` (parsed JSON log lines from Winston files) | `422`, `500` | `adapters.logapi.getLogs(password)` |
