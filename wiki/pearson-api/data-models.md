---
title: "pearson-api Data Models & Entities"
scope: "pearson-api"
repos: ["pearson-api"]
source_files:
  - "pearson-api/src/adapters/localdb/index.js"
  - "pearson-api/src/adapters/localdb/models/users.js"
  - "pearson-api/src/adapters/localdb/models/shadow-user.js"
  - "pearson-api/src/adapters/localdb/models/token.js"
  - "pearson-api/src/adapters/localdb/models/metadata.js"
  - "pearson-api/src/adapters/localdb/models/bulk-payload.js"
  - "pearson-api/src/adapters/localdb/models/gallery.js"
  - "pearson-api/src/adapters/localdb/models/list.js"
  - "pearson-api/src/adapters/localdb/models/project.js"
  - "pearson-api/src/adapters/localdb/models/chat.js"
  - "pearson-api/src/entities/user.js"
  - "pearson-api/src/entities/token.js"
  - "pearson-api/src/entities/metadata.js"
  - "pearson-api/src/entities/bulk-payload.js"
  - "pearson-api/src/entities/gallery.js"
tags: ["pearson-api", "mongodb", "mongoose", "schemas", "entities", "data-models"]
last_verified: "2026-12-16"
---

# `pearson-api` Data Models & Entities

`pearson-api` persists state in MongoDB via 9 Mongoose models exposed through `LocalDB` (`pearson-api/src/adapters/localdb/index.js`) and validates domain inputs through 5 entity classes (`pearson-api/src/entities/`).

> **Note on relationships:** None of the schemas use Mongoose `ObjectId` `ref` constraints; cross-collection references are stored as plain `String` IDs or untyped `Array` elements (`projectId`, `owner`, `tokenId`, `payloadId`, etc.).

## Entity Relationship Overview

```mermaid
erDiagram
  USER ||--o{ PROJECT : "projects[] (project._id)"
  USER ||--o{ METADATA : "owner / sharedPayloads[]"
  USER ||--o{ BULK_PAYLOAD : "owner"
  USER ||--o{ GALLERY : "owner / admins[]"
  USER ||--o{ CHAT : "users[] / usersToNotify[]"
  SHADOW_USER ||--o{ METADATA : "sharedPayloads[]"
  PROJECT ||--o{ METADATA : "projectId (project._id)"
  PROJECT ||--o{ BULK_PAYLOAD : "projectId (project._id)"
  PROJECT ||--o{ TOKEN : "tokens[] (tokenId)"
  METADATA ||--o{ CHAT : "chats[] (chat._id)"
  METADATA ||--o{ LIST : "lists[] (list._id)"
  METADATA ||--o{ TOKEN : "tokenizedIds[]"
  GALLERY ||--o{ TOKEN : "tokenIds[] / contributingUsers[]"
  LIST ||--o{ METADATA : "payloads[] / agreements[]"
  BULK_PAYLOAD ||--o| METADATA : "payloadId / thumbnailPayloadId"
  BULK_PAYLOAD ||--o| TOKEN : "txid (tokenId)"
```

---

## Mongoose Models (`src/adapters/localdb/models/`)

### 1. `user` (`models/users.js`, exposed as `localdb.Users`)

| Field | Type | Constraints / Default | Notes |
| --- | --- | --- | --- |
| `type` | `String` | default `'user'` | `'user'` or `'admin'` |
| `name` | `String` | optional | Display name |
| `username` | `String` | optional | Username |
| `password` | `String` | `required: true` | Hashed in `pre('save')` via `bcryptjs` (salt rounds: 10) |
| `downloads` | `Array` | optional | User download tracking |
| `mnemonic` | `String` | optional | 12-word BCH HD wallet mnemonic for user's wallets |
| `email` | `String` | `required: true`, `unique: true`, regex validated | `/^\w+([\.-]?\w+)*@\w+([\.-]?\w+)*(\.\w{2,3})+$/` (rejects >3-char TLDs like `.info`/`.tech`) |
| `projects` | `Array` | optional | Array of `Project` MongoDB IDs the user can access |
| `sharedPayloads` | `Array` | optional | Array of `Metadata` (Payload) MongoDB IDs shared with this user |
| `nftSharedCollections` | `Array` | optional | Publicly sharable NFT collections (each holds `publicId`, `name`, `hdIndex`, `slpAddress`, `cashAddress`, `tokens`, etc.) |
| `nextHDIndex` | `Number` | default `1` | Next HD derivation index for `nftSharedCollections` wallets |
| `chatId` | `Number` | default `null` | Associated Telegram chat ID |
| `chatIdTimestamp` | `Date` | default `null` | Timestamp when `chatId` was linked |
| `emailVerified` | `Boolean` | default `false` | Email verification status |
| `emailVerificationCode` | `Number` | default `null` | Numeric code emailed to verify account |
| `credit` | `Object` | default `{ available: 0, lastFreeCreditLoad: null, totalCreditSpend: 0, freeCreditLimit: 10, organization: null }` | Tokenization credit balance & tracking (call `user.markModified('credit')` on mutation!) |
| `tosVersion` | `String` | default `'0.0.0'` | Last accepted Terms of Service version |
| `createdType1Tokens` | `[Object]` | default `[]` | History of Type-1 tokens minted by this user |
| `createdType65Tokens` | `[Object]` | default `[]` | History of Type-65 tokens minted by this user |

**Hooks & Instance Methods:**
- `pre('save')`: hashes `password` with `bcryptjs.genSalt(10)` if `isModified('password')`.
- `validatePassword(password)`: returns `Promise<boolean>` via `bcrypt.compare`.
- `generateToken()`: delegates to `src/adapters/jwt.js` (`jwtUtils.generateToken(user)`).

---

### 2. `shadowUser` (`models/shadow-user.js`, exposed as `localdb.ShadowUsers`)

Temporary placeholder created when a payload is shared with an email address that does not yet have a `user` account. Automatically swept after expiry by `src/adapters/sweep.js` (daily interval in `bin/server.js`).

| Field | Type | Constraints / Default | Notes |
| --- | --- | --- | --- |
| `sharedPayloads` | `Array` | optional | Array of `Metadata` IDs shared with this email |
| `dateCreated` | `String` | `required: true` | Creation date string (used by `sweep.shadowUserSweep()`) |
| `email` | `String` | `required: true`, `unique: true`, regex validated | Same email regex as `user` |

---

### 3. `token` (`models/token.js`, exposed as `localdb.Token`)

Tracks SLP token metadata, mutable/immutable CIDs, pinning queue status, cached token data, marketplace fields, and collection display sort order.

| Field | Type | Constraints / Default | Notes |
| --- | --- | --- | --- |
| `tokenId` | `String` | `required: true`, `index: true` | SLP Token ID (genesis txid) |
| `mutableDataAdress` | `String` | optional | **Note typo in field name (`Adress`, single `d`)** — BCH address holding mutable data OP_RETURN pointer |
| `mutableDataCid` | `String` | optional | IPFS CID of the mutable JSON document |
| `immutableDataCid` | `String` | optional | IPFS CID of the immutable JSON document |
| `inPinQueue` | `Boolean` | default `false` | `true` while awaiting P2WDB/pinning queue processing |
| `tokenData` | `String` | default `null` | Stringified JSON cache of full token data |
| `lastUpdatedTokenData` | `Number` | default `null` | Epoch timestamp (ms) when `tokenData` cache was refreshed |
| `marketData` | `Object` | default `null` | Marketplace listing metadata |
| `onSale` | `Boolean` | default `false` | Whether listed for sale |
| `maxCopies` | `Number` | default `null` | Maximum allowed copies |
| `copies` | `Number` | default `0` | Copies count |
| `allowResale` | `Boolean` | default `false` | Resale flag |
| `sortNum` | `Number` | default `null`, `index: true` | Dense 0-based display order within its collection (`null` = unsorted, ordered after positioned tokens) |

---

### 4. `metadata` (`models/metadata.js`, exposed as `localdb.Metadatas`)

Also referred to throughout the codebase as a **Payload**. Represents an uploaded file (or versioned document) attached to a `Project`, including encryption, IPFS CIDs, BCH memo txids, HD addresses, sharing permissions, and minted token IDs.

| Field | Type | Constraints / Default | Notes |
| --- | --- | --- | --- |
| `schemaVersion` | `Number` | `required: true` | Schema version number |
| `projectId` | `String` | `required: true` | Parent `Project` MongoDB `_id` |
| `projectLabel` | `String` | optional | Cached human-readable project label |
| `title` | `String` | optional | Human-readable title / filename |
| `ipfsFileRetrievalHash` | `String` | `required: true` | IPFS CID to retrieve the stored file (encrypted unless public) |
| `abstract` | `String` | optional | Description / abstract |
| `inNetworkSharing` | `Boolean` | optional | Sharing toggle |
| `outNetworkSharing` | `Boolean` | optional | Sharing toggle |
| `keywords` | `Array` | optional | Search keywords |
| `meta` | `Object` | optional | Extensible arbitrary metadata object |
| `isArchived` | `Boolean` | default `false` | Soft-archive flag |
| `isSharingAgreement` | `Boolean` | default `false` | True if payload is a sharing agreement |
| `isPublic` | `Boolean` | default `false` | If `true`, file is not encrypted |
| `owner` | `String` | `required: true` | Owner `User` MongoDB `_id` |
| `ipfsOriginalHash` | `String` | optional | IPFS CID of the unencrypted original file |
| `sha256Hash` | `String` | optional | SHA-256 hash of the original file |
| `isNDA` | `Boolean` | default `false` | True if payload represents an NDA |
| `fileTxId` | `String` | optional | BCH Memo transaction ID for the file |
| `isThumbnail` | `Boolean` | default `false` | True if this payload is a thumbnail for another payload/token |
| `createdTimestamp` | `String` | `required: true` | ISO/string upload timestamp |
| `lastAccessed` | `String` | optional | Last access timestamp |
| `userIdUpload` | `String` | optional | User ID who uploaded the file |
| `updateIndex` | `Number` | optional | Incremented on metadata updates |
| `jsonTxId` | `String` | optional | BCH Memo txid of exported JSON metadata |
| `fileAccess` | `Array` | optional | Audit log of file-access events |
| `ipfsJsonRetrievalHash` | `String` | optional | IPFS CID of exported encrypted JSON of this model |
| `previousVersion` | `String` | optional | Previous `Metadata` `_id` for version chaining |
| `sharedPermissions` | `Array` | optional | Array of permission objects |
| `chats` | `Array` | optional | Associated `Chat` MongoDB IDs |
| `lists` | `Array` | optional | Associated `List` MongoDB IDs |
| `sharedWith` | `Array` | optional | Users/emails payload is shared with |
| `address` | `String` | optional | BCH address (`m/44'/145'/...`) identifying this metadata |
| `hdIndex` | `Number` | optional | Derivation index allocated from parent `Project.nextHDIndex` |
| `slpAddress` | `String` | `required: true` | SLP address (`m/44'/245'/...`) |
| `mspAddress` | `String` | `required: true` | MSP / mutable-data address (`m/44'/345'/...`) |
| `isEncrypted` | `Boolean` | default `false` | Whether the stored IPFS file is encrypted |
| `tokenizedIds` | `Array` | default `[]` | Array of SLP `tokenId`s minted from this payload |
| `isPubliclyAvailable` | `Boolean` | default `false` | Whether original unencrypted content should be pinned publicly |
| `fileType` | `String` | optional | Detected MIME type |

---

### 5. `bulkPayload` (`models/bulk-payload.js`, exposed as `localdb.BulkPayload`)

One document per NFT job in a bulk tokenization batch (`POST /macro/payload/bulk` and `POST /macro/payload/bulk/:batchId/items`). Exports static `BulkPayload.STATUSES = ['queued', 'processing', 'completed', 'failed']`.

| Field | Type | Constraints / Default | Notes |
| --- | --- | --- | --- |
| `batchId` | `String` | `required: true` | Shared identifier across all items in a batch |
| `projectId` | `String` | `required: true` | Collection/Project `_id` used to mint (worker serializes per `projectId`) |
| `owner` | `String` | `required: true` | Submitting `User` `_id` |
| `status` | `String` | enum `STATUSES`, default `'queued'`, `required: true` | `queued` -> `processing` -> `completed` \| `failed` |
| `error` | `String` | default `null` | Failure reason if `status === 'failed'` |
| `payloadId` | `String` | default `null` | Created content `Metadata` `_id` |
| `thumbnailPayloadId` | `String` | default `null` | Created thumbnail `Metadata` `_id` (if `thumbnailFileName` provided) |
| `txid` | `String` | default `null` | Minted SLP token genesis `txid` (`tokenId`) |
| `creditReserved` | `Number` | `required: true`, default `1` | Credits held upfront at enqueue |
| `creditRefunded` | `Boolean` | default `false` | Set `true` once credit is refunded on failure |
| `originalFileName` | `String` | optional | Uploaded TUS filename in `files/` |
| `thumbnailFileName` | `String` | optional | Optional thumbnail TUS filename in `files/` |
| `title` | `String` | optional | NFT title |
| `metadata` | `Object` | default `{}` | Additional metadata passed to payload creation |
| `customData` | `Object` | default `{}` | Custom JSON stored in mutable/token data |
| `addToGallery` | `Boolean` | default `false` | Whether to add minted token to default public gallery |
| `destAddr` | `String` | default `null` | Optional destination SLP address to transfer token after minting |
| `processingStartedAt` | `Date` | default `null` | Timestamp when worker claimed the row (for stale-job recovery on restart) |
| `dateCreated` | `String` | optional | ISO date string |

---

### 6. `gallery` (`models/gallery.js`, exposed as `localdb.Gallery`)

Represents a Public Gallery aggregating tokens contributed by one or more users.

| Field | Type | Constraints / Default | Notes |
| --- | --- | --- | --- |
| `owner` | `String` | `required: true` | Creator `User` `_id` |
| `contributingUsers` | `Array` | default `[]` | Array of `{ userId, tokenIds: [...] }` entries |
| `tokenIds` | `Array` | default `[]` | Flat array of `tokenId`s in the gallery |
| `description` | `String` | optional | Gallery description |
| `admins` | `Array` | default `[]` | Array of admin `User` `_id`s |
| `tags` | `Array` | default `[]` | Filter tags |
| `category` | `String` | optional | Category string |

---

### 7. `list` (`models/list.js`, exposed as `localdb.List`)

Groups payloads with associated legal agreements (NDAs / sharing agreements) for batch sharing.

| Field | Type | Constraints / Default | Notes |
| --- | --- | --- | --- |
| `payloads` | `Array` | optional | Array of `Metadata` `_id`s |
| `agreements` | `Array` | optional | Array of legal-agreement `Metadata` `_id`s |

---

### 8. `project` (`models/project.js`, exposed as `localdb.Projects`)

Represents a **Project** (presented in Token Tiger UI as a **Collection**). Holds project-scoped encryption keys, HD derivation counter, token group ID (for Type-65 NFTs), and associated tokens.

| Field | Type | Constraints / Default | Notes |
| --- | --- | --- | --- |
| `schemaVersion` | `Number` | `required: true` | Schema version |
| `projectId` | `String` | optional | Project BCH address (index 0 derived address) |
| `projectLabel` | `String` | optional | Human-readable collection/project name |
| `projectManagers` | `Array` | optional | Array of manager user IDs / objects |
| `bchEncryptionKey` | `String` | optional | Key for encrypting OP_RETURN data written to BCH |
| `ipfsEncryptionKey` | `String` | optional | Key for encrypting binary files prior to IPFS upload |
| `metadataLinks` | `Array` | optional | Array of metadata IPFS hashes tracking access |
| `meta` | `Object` | optional | Extensible metadata (often holds wallet mnemonic/keys — handle carefully) |
| `nextHDIndex` | `Number` | `required: true`, default `0` | Next HD derivation index for payloads/tokens in this project |
| `tokens` | `Array` | optional | Associated token IDs / objects |
| `tokensType` | `Number` | default `1` | SLP token type (`1` = Type-1 fungible/NFT, `65` = Type-65 NFT child) |
| `tokenGroupId` | `String` | optional | Parent Group Token ID (used when `tokensType === 65`) |
| `hidden` | `Boolean` | default `false` | Soft-hide flag for deleted/archived collections |

---

### 9. `chat` (`models/chat.js`, exposed as `localdb.Chat`)

In-app comment/chat thread attached to a `Project` or `Payload` (`Metadata`).

| Field | Type | Constraints / Default | Notes |
| --- | --- | --- | --- |
| `schemaVersion` | `Number` | `required: true` | Schema version |
| `projectId` | `String` | optional | Parent `Project` MongoDB `_id` |
| `payloadId` | `String` | optional | Parent `Metadata` MongoDB `_id` |
| `users` | `Array` | optional | Array of `User` `_id`s with access |
| `usersToNotify` | `Array` | optional | Array of `User` `_id`s for email notifications |
| `logsFull` | `Array` | optional | Full array of `{ userId, text, timestamp }` entries |
| `logsRecent` | `Array` | optional | Cached slice of recent entries from `logsFull` |

---

## Domain Entities (`src/entities/`)

Entities perform pure, stateless input validation before use-cases persist data.

| Entity | File | Methods | Validation Rules |
| --- | --- | --- | --- |
| `User` | `src/entities/user.js` | `validate({ name, email, password, ignoreEmailCheck })` | Requires non-empty string `email` and `password`; `name` is optional; lowercases `email` |
| `Token` | `src/entities/token.js` | `validate(inputObj)` | Requires non-empty string `tokenId` and `mutableDataAdress` (note spelling) |
| `Token` | `src/entities/token.js` | `validateSort({ projectId, publicId, tokens })` | Requires **exactly one** of `projectId` or `publicId` (string); `tokens` must be non-empty array of `<= 1000` `{ tokenId: string, sortNum: int >= 0 }` with unique `tokenId`, unique `sortNum`, and **dense `0..n-1` sequence** |
| `Token` | `src/entities/token.js` | `validateSortOrder({ tokens })` | `tokens` must be non-empty array of `<= 1000` unique non-empty `tokenId` strings |
| `Metadata` | `src/entities/metadata.js` | `validate(inputObj)` | Requires `schemaVersion` (number), `projectId` (string), `owner` (string); **forbids** caller supplying `updateIndex`, `createdTimestamp`, or `lastAccessed` |
| `BulkPayload` | `src/entities/bulk-payload.js` | `validate(inputObj)` | Requires string `batchId`, `projectId`, `owner`; optional `status` in `STATUSES` (defaults `'queued'`), `creditReserved` (number, defaults `1`), `creditRefunded` (boolean, defaults `false`), string `payloadId`/`txid`/`error` |
| `Gallery` | `src/entities/gallery.js` | `validate(inputObj)` | Requires non-empty string `owner` and `description` |
