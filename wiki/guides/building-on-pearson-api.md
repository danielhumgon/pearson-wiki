---
title: "Playbook: Building New Apps & Specs on pearson-api"
scope: "guides"
repos: ["pearson-api", "payment-api", "token-tiger-v1", "token-tiger-cli-v1", "tokentiger-collector-spa", "tokentiger-embed-app"]
source_files:
  - "pearson-api/config/env/common.js"
  - "pearson-api/src/controllers/rest-api/index.js"
  - "pearson-api/src/use-cases/bulk-payload-use-cases.js"
  - "token-tiger-cli-v1/src/lib/tus-upload.js"
  - "token-tiger-cli-v1/src/commands/create-bulk-tokens.js"
  - "tokentiger-embed-app/config.json"
tags: ["guide", "playbook", "recipes", "spec-template", "pearson-api", "onboarding"]
last_verified: "2026-12-16"
---

# Playbook: Building New Apps & Specs on `pearson-api`

Use this guide when designing a new application, integration, or feature specification on top of **`pearson-api`**. All recipes below reflect **verified production behavior** (including quirks and constraints) as of `2026-12-16`.

---

## 1. Before You Design: Key Constraints & Invariants

| Constraint | Value / Rule | Source |
|---|---|---|
| Base URL (dev default) | `http://localhost:5001` (`PORT`, env selected via **`PEARSON_ENV`**, not `KOA_ENV`) | `pearson-api/config/index.js` |
| Auth Header | `Authorization: Bearer <jwt>` (24-hour TTL; check via `GET /auth/expiration`) | `pearson-api/src/adapters/jwt.js` |
| Credit Costs | Mint = **`1.0`** credit; Mutable update = **`0.1`**; Token export = **`0.1`**; Marketplace fee = **`1.0`** (`MARKET_FEE`); New user starts with **`3`** credits | `pearson-api/config/env/common.js` |
| Bulk Batch Limit | Max **`10`** items per `POST /macro/payload/bulk` or `POST /macro/payload/bulk/:batchId/items` call (you can append multiple chunks of 10 to the same `batchId`) | `config.maxBulkPayload` |
| Bulk Worker Cadence | Processes **1 queued item every 15s**, serialized per `projectId` (different projects do not block each other's UTXOs, though the single worker runs 1 item per tick) | `timer-controllers.js:51` |
| Daily Reboot | `pearson-api` calls `process.exit()` at **03:00 UTC-4** every day (expect PM2 restart; avoid triggering long sync mints right at 03:00 UTC-4) | `timer-controllers.js:96-125` |
| TUS Filename Sanitization | `POST /files` + `PATCH /files/:id` replaces all whitespace in `filename` with `-` (`/\s+/g`) and drops the file in `pearson-api/files/<sanitized>`. **Prefix filenames with `${Date.now()}-${seq}-`** to prevent collisions with other users! | `rest-api/files/controller.js` |
| Email Regex Limit | Registration/email validation rejects TLDs longer than 3 chars (e.g., `.info`, `.studio` fail!) | `models/users.js:27` |
| Field Spelling Trap | Token's mutable address is spelled **`mutableDataAdress`** (single `d`) everywhere in DB & JSON | `models/token.js:5` |
| Error Status Convention | Business-logic and validation errors almost always return HTTP **`422`** with plain-text `err.message` (not JSON `{ error }`). Auth failures return `401`; missing resources `404` or `422`. | `rest-api/*/controller.js` |
| Security Hygiene | Never forward raw `GET /users` or `GET /users/:id` responses to untrusted clients — they currently include BCH `mnemonic` and `nftSharedCollections[].wif`! See [Auth & Security](../architecture/auth-and-security.md). | `src/use-cases/user.js:167,181` |

---

## 2. Canonical Recipes

### Recipe A: Authenticate & Keep Session Fresh
```http
POST {{PEARSON_API}}/auth
Content-Type: application/json

{ "email": "dev@example.com", "password": "<password>" }
```
- Returns `200 { "token": "<jwt>", "user": { "_id", "email", "credit", "projects", "tosVersion", ... } }`.
- Check remaining TTL on startup via `GET /auth/expiration` (`Authorization: Bearer <jwt>`) → `{ exp, now }`. Re-authenticate when remaining time < 1 hour.
- For **new user signup**: `POST /users` with `{ "user": { "email", "password", "name": "...", "ignoreEmailCheck": true } }` → returns `{ user, token }` and automatically provisions a matching `payment-api` account (with `password = user._id`).
- If your app integrates **credit purchases**, also authenticate against `payment-api`: `POST {{PAYMENT_API}}/auth` with `{ "email": user.email, "password": user._id }`.

### Recipe B: Create a Project (Collection) & Sharable Collection
```http
# 1. Create a Type-1 Project (collection)
POST {{PEARSON_API}}/projects
Authorization: Bearer <jwt>
Content-Type: application/json

{
  "project": {
    "schemaVersion": 1,
    "projectLabel": "My App Collection",
    "tokensType": 1,
    "isPublic": false
  }
}
```
> **Pitfall:** Avoid calling `PUT /projects/:id` with a `meta` object unless you know the bug in `adapters/project.js:221` has been patched — `getProject` strips `meta.mnemonic`, and `updateProject` can overwrite it with `undefined`.

```http
# 2. Create a Sharable Collection (publicly viewable without auth)
POST {{PEARSON_API}}/users/share/nft/create
Authorization: Bearer <jwt>
Content-Type: application/json

{ "sharableCollection": { "collectionLabel": "Public Showcase" } }
```
Look up the newly added entry in `response.user.nftSharedCollections[]` to obtain its `publicId` and `slpAddress`.

### Recipe C: Upload Files via TUS + Mint Tokens (Recommended: Bulk Pipeline)
Always prefer the **async bulk pipeline** (`/macro/payload/bulk`) over synchronous `/macro/metadata` + `/token/tokenize-payload` for Type-1 NFTs (even for single items — this is how `token-tiger-v1`'s `CreateNFT` works today!). It prevents HTTP timeouts, handles per-project UTXO locking, retries up to 3 times, and auto-refunds credits on permanent failure.

1. **Upload original & thumbnail files via TUS** (`tus-js-client` or `@uppy/tus`) to `{{PEARSON_API}}/files`:
   - Prefix both filenames uniquely (e.g., `${Date.now()}-1-art.png`, `${Date.now()}-1-thumb.png`).
   - Replace spaces with `-` locally to compute the exact server filename.
   - Wait ~1 second after TUS upload completes (for `fs.renameSync` in `EVENT_UPLOAD_COMPLETE`).
2. **Enqueue 1–10 items:**
   ```http
   POST {{PEARSON_API}}/macro/payload/bulk
   Authorization: Bearer <jwt>
   Content-Type: application/json

   {
     "items": [
       {
         "originalFileName": "1734360000000-1-art.png",
         "thumbnailFileName": "1734360000000-1-thumb.png",
         "title": "Artwork #1",
         "metadata": {
           "schemaVersion": 1,
           "projectId": "<projectId>",
           "owner": "<userId>",
           "ignoreEncryption": false
         },
         "customData": {
           "ticker": "ART1",
           "about": "Optional description",
           "nsfw": false,
           "userData": { "edition": 1 }
         },
         "addToGallery": false
       }
     ]
   }
   ```
   - Returns `{ success: true, batchId, itemCount, status: "queued" }`.
   - For >10 items, append subsequent chunks of ≤10 via `POST /macro/payload/bulk/:batchId/items`.
3. **Poll status** every 5–10 seconds:
   - `GET /macro/payload/bulk/:batchId` → inspect `items[].status` (`queued` | `processing` | `completed` | `failed`), `items[].tokenId`, `items[].errorMessage`.
   - Or overview of all user batches: `GET /macro/payload/bulk/user/:userId`.

> **When to use synchronous minting instead:** Only for **Fungible SLP tokens** (`qty > 1`, `decimals > 0`) or **Type-65 Child NFTs** (`isNFT: true`): upload thumb + main via TUS → `POST /macro/metadata` (thumb, `ignoreEncryption: true`) → `POST /macro/metadata` (main, `meta.filePreview = thumbCid`) → `POST /token/tokenize-payload`.

### Recipe D: Build a Zero-Auth Public Viewer / Embed App
Pattern proven by [`tokentiger-embed-app`](../clients/tokentiger-embed-app.md) and [`tokentiger-collector-spa`](../clients/tokentiger-collector-spa.md) — uses only **2 public `pearson-api` endpoints** + IPFS Gateway:
1. `GET {{PEARSON_API}}/users/share/nft/:userId/:publicId` → returns `{ collectionLabel, bchAddress, slpAddress, tokens: [{ tokenId, sortNum }] }`.
2. `POST {{PEARSON_API}}/token/data` with `{ "tokenIds": ["<id1>", ...] }` → returns hydrated token objects with `mutableDataCid`, `immutableDataCid`, `icon`, etc.
3. Fetch mutable/immutable JSON & media directly from `{{IPFS_GATEWAY}}/ipfs/view/<cid>/data.json` and `{{IPFS_GATEWAY}}/ipfs/view/<iconCid>`.
4. (Optional) Link purchase CTAs to `${TOKEN_TIGER_WEB}/buy/${tokenId}` (note: buyers must log in on `token-tiger-v1` to complete purchase).

### Recipe E: Update Mutable Data Post-Mint (0.1 credit)
1. Optional: upload new icon via TUS (`/files`), or pin embedded media via `POST /ipfs/psffpp` (`{ fileName }`).
2. Call `POST /token/update/mutable`:
   ```json
   {
     "tokenId": "<slpTokenId>",
     "fileName": "<optional-tus-icon-filename>",
     "customData": { "about": "Updated description", "nsfw": false, "userData": {} }
   }
   ```
   > **Preserve system keys:** Never overwrite `payloadId`, `mediaType`, `payloadCid`, `createdAt`, or `marketData` when sending full mutable JSON objects (follow `token-tiger-v1/src/pages/editor.js`'s protected-key list).

---

## 3. Reusable Patterns From Existing Clients

| Need | Reference Implementation |
|---|---|
| Configurable white-label viewer via JSON file | `tokentiger-embed-app/config.json` (copied to `src/config.json` via `npm run copy-config`) + `src/hooks/state.js` |
| Headless Node.js TUS upload + bulk batch watcher | `token-tiger-cli-v1/src/lib/tus-upload.js` + `src/commands/create-bulk-tokens.js` & `show-bulk-batch.js` |
| Client-side thumbnail generation (image/video/PDF/MD/audio) | `token-tiger-v1/src/components/uppy-handler.js` |
| Coalesced optimistic drag-and-drop sort persistence (`POST /token/sort`) | `token-tiger-v1/src/pages/collections.js` |
| Direct on-chain SLP fallback without trusting cached `Token.tokenData` | `tokentiger-collector-spa/src/components/get-nfts/index.js` (`window.SlpWallet` in `consumer-api` mode) |
| Dual-rail Stripe Embedded + BCH ZMQ credit purchase UI | `token-tiger-v1/src/components/buyCreditsModal.js` & `stripePaymentForm.js` |

---

## 4. Required Environment Variables for a New Client App

```bash
# Minimum for a Read-Only Viewer App
API_URL=https://api.tokentiger.com          # pearson-api base URL
IPFS_GATEWAY=https://files.tokentiger.com   # public gateway (/ipfs/view/<cid>)

# Additional for a Creator / Full-Featured App
PAYMENT_API_URL=https://pay.tokentiger.com  # payment-api base URL (if selling credits)
STRIPE_PUBLISHABLE_KEY=pk_live_<REDACTED>   # Stripe Elements (if Stripe embedded)
PUBLIC_GALLERY_ID=<mongodb-objectid>        # optional public gallery display
INBOX_GALLERY_ID=<mongodb-objectid>         # optional gallery submission target
TOKEN_EXPLORER_URL=https://token.fullstack.cash/?tokenid=
```

---

## 5. Specification Template (For Proposing New Apps or Features)

Copy and fill out this template whenever asking an LLM or engineer to spec a new app or `pearson-api` enhancement:

```markdown
# Feature / App Specification: <Title>

## 1. Objective & User Story
- **Goal:** <1-2 sentences>
- **Target Repo(s):** <new repo | pearson-api | payment-api | client>
- **Actors & Auth Level:** <Public | Authenticated User | Admin | Service-to-Service>

## 2. Existing `pearson-api` / `payment-api` Capabilities Reused
| Step | Method & Endpoint | Auth | Credit Cost | Notes / Constraints |
|---|---|---|---|---|
| 1 | `POST /auth` | Public | 0 | 24h JWT |
| ... | ... | ... | ... | ... |

## 3. Proposed Backend Changes (if any)
- **New/Modified Models:** <field, type, index, default>
- **New/Modified Endpoints:** <method, path, middleware validator, request/response JSON, status codes>
- **Use-Case / Invariant Rules:** <ownership checks, credit deductions, idempotency, UTXO serialization>
- **Background Jobs / Timers:** <interval, failure recovery, stale-lock handling>

## 4. Security & Data-Exposure Checklist
- [ ] All non-public routes explicitly `await validators.ensureUser / ensureAdmin / ensureTargetUserOrAdmin`
- [ ] Resource ownership verified server-side (not just JWT validity)
- [ ] Response strips sensitive fields (`-password`, `-mnemonic`, `-nftSharedCollections.wif`, `-meta.mnemonic`)
- [ ] Uploaded filenames sanitized against path traversal and collisions
- [ ] No hardcoded secrets, WIFs, or gateway URLs; all secrets read from env vars
- [ ] Input validation & HTTP `422`/`403`/`404` error mapping defined

## 5. Client / UX Flow & Failure Modes
- Happy path sequence (Mermaid diagram or numbered steps)
- Retry / timeout / offline / insufficient-credits handling
- Polling intervals (if async bulk pipeline is used)

## 6. Verification Plan
- Unit tests (`mocha` + `sinon`), E2E tests (`PEARSON_ENV=test`), manual smoke tests
- Wiki pages to update after implementation (per `wiki/MAINTENANCE.md`)
```
