---
title: "End-to-End System Flows"
scope: "architecture"
repos: ["pearson-api", "payment-api", "token-tiger-v1", "token-tiger-cli-v1", "tokentiger-collector-spa", "tokentiger-embed-app"]
source_files:
  - "pearson-api/src/use-cases/user.js"
  - "pearson-api/src/use-cases/metadata-use-cases.js"
  - "pearson-api/src/use-cases/token-use-cases.js"
  - "pearson-api/src/use-cases/bulk-payload-use-cases.js"
  - "pearson-api/src/use-cases/gallery-use-cases.js"
  - "pearson-api/src/controllers/rest-api/files/controller.js"
  - "pearson-api/src/controllers/rest-api/macro/controller.js"
  - "pearson-api/src/controllers/timer-controllers.js"
  - "pearson-api/src/controllers/chat-bot/index.js"
  - "payment-api/src/use-cases/payment.js"
  - "payment-api/src/use-cases/user.js"
  - "payment-api/src/adapters/zmq.js"
  - "token-tiger-v1/src/components/loginForm.js"
  - "token-tiger-v1/src/components/uppy-handler.js"
  - "token-tiger-v1/src/components/batch-create.js"
  - "token-tiger-v1/src/components/buyCreditsModal.js"
  - "tokentiger-collector-spa/src/services/token-tiger/token.js"
  - "tokentiger-collector-spa/src/services/token-tiger/users.js"
  - "tokentiger-embed-app/src/services/tokenTiger.js"
tags: ["architecture", "flows", "mermaid", "sequence-diagrams", "tus", "bulk", "payments", "galleries"]
last_verified: "2026-12-16"
---

# End-to-End System Flows

Verified sequence diagrams and step-by-step code traces for the 7 critical workflows across the Pearson / Token Tiger ecosystem.

---

## Flow 1: User Signup, Login & Shadow-User Lifecycle

```mermaid
sequenceDiagram
  autonumber
  participant C as Client (Web / CLI)
  participant P as pearson-api (:5001)
  participant M as MongoDB (pearson)
  participant PAY as payment-api (:5020)
  participant SMTP as Nodemailer SMTP

  Note over C,M: A. Registration & Shadow-User Promotion
  C->>P: POST /users { user: { email, password, name?, ignoreEmailCheck? } }
  P->>M: Check ShadowUser by email
  P->>P: bch.createWallet() → 12-word mnemonic + seeds
  P->>M: Save User (bcrypt password, credit.available = 3, type = 'user')
  alt Matching ShadowUser existed
    P->>M: Copy sharedPayloads to User & delete ShadowUser
  end
  P->>PAY: POST /users { user: { email, pearsonId: user._id, password: user._id } }
  PAY-->>P: Derive HD BCH deposit address (m/44'/245'/0'/0/<idx>) & return user
  opt ignoreEmailCheck is falsy
    P->>SMTP: Send welcome / verification email
  end
  P-->>C: 200 { user, token (24h JWT) }

  Note over C,PAY: B. Dual-Login & ToS Check (token-tiger-v1)
  C->>P: POST /auth { email, password }
  P-->>C: 200 { token, user }
  C->>PAY: POST /auth { email: user.email, password: user._id }
  PAY-->>C: 200 { token (paymentJwt), user (paymentUser) }
  C->>P: GET /users/addr/:userId (Bearer JWT)
  P-->>C: { addresses: { cashAddress, slpAddress } }
  C->>P: GET /tos/version (Bearer JWT)
  opt user.tosVersion !== version
    C->>P: GET /tos/content → User clicks Accept → PUT /users/:id { user: { tosVersion } }
  end

  Note over P,M: C. Shadow-User Expiration (Background)
  loop Every 24 hours (bin/server.js)
    P->>M: sweep.shadowUserSweep(30) → delete ShadowUsers older than 30 days
  end
```

**Key Code References:** `pearson-api/src/use-cases/user.js` (`createUser`), `pearson-api/src/adapters/payment.js`, `pearson-api/src/adapters/sweep.js`, `token-tiger-v1/src/components/loginForm.js`, `token-tiger-v1/src/components/clickwrap.js`.

---

## Flow 2: File Upload (TUS/Uppy), Encryption & IPFS / PSFFPP Pinning

```mermaid
sequenceDiagram
  autonumber
  participant C as Client (Uppy / tus-js-client)
  participant TUS as pearson-api /files (tus-node-server)
  participant FS as Local Disk (files/ & encrypted-files/)
  participant UC as MetadataUseCases / IPFSUseCases
  participant IPFS as Embedded Helia or js-ipfs
  participant STAGE as stage-file.tokentiger.com
  participant BCH as BCH / PSFFPP or P2WDB

  C->>TUS: POST /files (Tus-Resumable: 1.0.0, Upload-Metadata: base64(filename))
  TUS-->>C: 201 Created (Location: /files/<tusId>)
  loop Chunks
    C->>TUS: PATCH /files/<tusId> (application/offset+octet-stream)
    TUS-->>C: 204 No Content (Upload-Offset)
  end
  Note over TUS,FS: On EVENT_UPLOAD_COMPLETE:<br/>sanitized = filename.replace(/\s+/g, '-')<br/>fs.renameSync('files/<tusId>', 'files/<sanitized>')
  TUS->>FS: Rename to files/<sanitized>

  Note over C,BCH: Subsequent Pinning (called by /macro/metadata, /macro/payload/bulk, or /ipfs/psffpp)
  C->>UC: Reference file by <sanitized> name
  alt ignoreEncryption = false (Private/Redeemable Payload)
    UC->>FS: zipLib.zipFiles() → encryption.encryptFiles() (AES-256-CBC, static IV) → encrypted-files/
  else ignoreEncryption = true (Thumbnail / Public Media)
    UC->>FS: Use raw files/<sanitized>
  end
  UC->>IPFS: Add file → local CID
  alt USE_PSFFPP is truthy
    UC->>STAGE: POST /ipfs/upload (multipart form) → CID + fileSize
    UC->>BCH: psffpp.retryQueue → broadcast 00510000 OP_RETURN pin claim (PSFFPP_WIF)
  else USE_P2WDB is truthy
    UC->>BCH: pinQueue.retryQueue → P2WDB pin claim (PIN_QUEUE_WIF)
  end
```

**Important Caveats:**
- `POST /files` and `PATCH /files/:id` require **no JWT**.
- Wait briefly (~1s, as `token-tiger-v1` does) after TUS `204` completion before referencing `<sanitized>` if running against slow disks, because rename happens in the `EVENT_UPLOAD_COMPLETE` handler.
- Always apply the exact space-to-hyphen rule (`filename.replace(/\s+/g, '-')`) when passing `encryptionFileName` / `originalFileName` / `thumbnailFileName` to downstream endpoints.

---

## Flow 3: Single Token / Payload Creation & Minting

There are **two** single-mint paths in production:
- **Path A (Synchronous — used by CLI `create-token`, Web Fungible, Web Type-65):** Calls `POST /macro/metadata` (twice: thumbnail + content) followed by `POST /token/tokenize-payload`.
- **Path B (Async 1-item Bulk — used by Web `CreateNFT` for Type-1 NFTs):** Uploads via TUS then calls `POST /macro/payload/bulk` with `items: [singleItem]` (see Flow 4).

```mermaid
sequenceDiagram
  autonumber
  participant C as Client (CLI / Web Pro Mode)
  participant MACRO as pearson-api /macro/metadata
  participant TOK as pearson-api /token/tokenize-payload
  participant BCH as BCH / SLP Network
  participant IPFS as IPFS + PSFFPP/P2WDB
  participant DB as MongoDB

  Note over C,DB: Step 1 — Upload thumbnail & main file via TUS (/files)

  Note over C,DB: Step 2 — Create Thumbnail Metadata (ignoreEncryption: true)
  C->>MACRO: POST /macro/metadata { metadata: { schemaVersion, projectId, owner }, encryptionFileName: thumb, ignoreEncryption: true }
  MACRO->>BCH: handleProjectFunds() — top up project wallet to >= 50,000 sats from main WIF
  MACRO->>IPFS: Pin thumbnail → thumbCid
  MACRO->>BCH: Write Memo OP_RETURN (txId), sleep 6000ms (EXPORT_TIMEOUT), write encrypted JSON Memo (jsonTxId)
  MACRO->>DB: Save thumbnail Metadata doc
  MACRO-->>C: { retrievalHash: thumbCid, memoTxID, metadataId: thumbMetaId }

  Note over C,DB: Step 3 — Create Main Payload Metadata (links thumb via meta.filePreview)
  C->>MACRO: POST /macro/metadata { metadata: { ..., meta: { filePreview: thumbCid } }, encryptionFileName: main, ignoreEncryption }
  MACRO->>IPFS: (Optionally zip+encrypt) + Pin main file → payloadCid
  MACRO->>BCH: Memo txId + 6000ms sleep + jsonTxId
  MACRO->>DB: Save main Metadata doc
  MACRO-->>C: { retrievalHash: payloadCid, memoTxID, metadataId }

  Note over C,DB: Step 4 — Mint SLP Token (Type-1 or Type-65)
  C->>TOK: POST /token/tokenize-payload { payloadId: metadataId, address?, customData?, isNFT? }
  TOK->>DB: Verify user.credit.available >= 1 (tokenizationCreditCost)
  TOK->>BCH: Generate fresh mutableDataWif + mutableDataAdress; fund mutable address (4,000 sats)
  TOK->>IPFS: Pin immutable data.json (immutableDataCid) & mutable data.json (mutableDataCid)
  TOK->>BCH: Broadcast PS002 pointer from mutableDataWif
  TOK->>BCH: Broadcast SLP Genesis tx (Type-1 or Type-65 child) → tokenId (txid)
  TOK->>DB: Save Token doc, push tokenId to Project.tokens[], deduct 1 credit from User
  TOK-->>C: 200 { success: true, txid: tokenId }
```

---

## Flow 4: Bulk Tokenization Pipeline (Jobs, Batches, Append, Retries, Status)

```mermaid
sequenceDiagram
  autonumber
  participant C as Client (Web CreateNFT / BatchCreate / CLI)
  participant API as pearson-api /macro/payload/bulk*
  participant DB as MongoDB (BulkPayload & User)
  participant W as TimerControllers (every 15s)
  participant PIPE as Metadata + Token + Gallery UseCases

  Note over C,DB: Step 1 — Upload all original & thumbnail files via TUS (/files)

  Note over C,DB: Step 2 — Enqueue Batch (1..10 items; or append via /:batchId/items)
  C->>API: POST /macro/payload/bulk { items: [1..10] }
  API->>DB: Verify project ownership, validate files exist in files/, check user.credit.available >= items.length
  API->>DB: Reserve/deduct items.length credits upfront from User
  API->>DB: Insert BulkPayload docs (shared UUID batchId, status: 'queued', retryCount: 0, maxRetries: 3)
  API-->>C: 200 { success: true, batchId, itemCount, status: 'queued' }

  opt Append More Items to Existing Batch
    C->>API: POST /macro/payload/bulk/:batchId/items { items: [1..10] }
    API->>DB: Verify batch ownership, deduct credits, insert new 'queued' rows with same batchId
    API-->>C: 200 { success: true, batchId, itemCount, status: 'queued' }
  end

  Note over W,PIPE: Step 3 — Background Serial Worker (non-overlapping 15s interval)
  loop Every 15 seconds (pauses interval during execution)
    W->>DB: Find active projectIds (status === 'processing') to enforce per-project UTXO lock
    W->>DB: Claim oldest 'queued' item whose projectId is NOT busy → set status = 'processing'
    W->>PIPE: 1) Optional thumbnail createMetadata + exportJsonEncrypted (6s wait)<br/>2) Main createMetadata + exportJsonEncrypted (6s wait)<br/>3) tokenizePayload (skipCreditDeduction = true)<br/>4) Optional addTokenToGallery
    alt Success
      W->>DB: Set status = 'completed', metadataId, tokenId, completedAt
    else Error
      alt retryCount + 1 < maxRetries (3)
        W->>DB: Increment retryCount, reset status = 'queued', record errorMessage
      else Retries Exhausted
        W->>DB: Set status = 'failed', refund 1 credit to User.credit.available
      end
    end
  end

  Note over C,API: Step 4 — Client Polling (Web polls every 8s; CLI show-bulk-batch --watch configurable)
  loop Until all items completed or failed
    C->>API: GET /macro/payload/bulk/user/:userId  (and/or GET /macro/payload/bulk/:batchId)
    API-->>C: { items, batches: [{ batchId, queued, processing, completed, failed, itemCount }] }
  end
```

**Operational Caveat:** Because `processingStartedAt` has no stale-lock recovery, if `pearson-api` exits (e.g., during the daily 3:00 AM UTC-4 `rebootApp` exit) while an item is `'processing'`, that `projectId` remains blocked until the stuck document is manually reset in MongoDB.

---

## Flow 5: Credits & Dual-Rail Payments (Stripe & BCH ZMQ)

```mermaid
sequenceDiagram
  autonumber
  participant U as User / token-tiger-v1
  participant PAY as payment-api (:5020)
  participant STR as Stripe API
  participant ZMQ as BCH Full Node ZMQ
  participant BCH as BCH Mainnet
  participant PAPI as pearson-api (:5001)

  Note over PAY,PAPI: Background: payment-api authenticates as Admin on pearson-api every 6 hours

  U->>PAY: GET /payments (check for existing 'in-process' payment; cancel if >10m old)

  rect rgb(235, 245, 255)
    Note over U,PAPI: Rail A — Stripe Embedded PaymentIntent
    U->>PAY: POST /payments { payment: { userId, type: 1|2, paymentMethod: 'Stripe', stripeUiMode: 'embedded' } }
    PAY->>STR: paymentIntents.create(amount, currency: 'usd', metadata: { paymentId })
    PAY-->>U: 200 { payment, clientSecret }
    U->>STR: stripe.confirmCardPayment(clientSecret, { payment_method: { card } })
    STR-->>U: paymentIntent.status === 'succeeded'
    U->>PAY: POST /payments/stripe/verify/:paymentId (Bearer paymentJwt)
    PAY->>STR: paymentIntents.retrieve(stripePaymentIntentId) → verify 'succeeded'
    PAY->>PAPI: POST /users/credit/add { userId: user.pearsonId, qty: creditsQuantity } (Admin JWT)
    PAY->>PAY: Mark payment status = 'completed', completedAt = Date.now()
    PAY-->>U: 200 { payment }
    U->>PAPI: GET /users/:id → refresh Redux credit balance
  end

  rect rgb(238, 252, 238)
    Note over U,PAPI: Rail B — Bitcoin Cash (BCH) + ZMQ + 30s Sweep
    U->>PAY: POST /payments { payment: { userId, type: 1|2, paymentMethod: 'Blockchain' } }
    PAY->>BCH: Fetch live BCH/USD price → compute priceSats
    PAY-->>U: 200 { payment (priceSats, creditsQuantity) }
    U->>PAY: GET /users/address/:pearsonId (polled every 5s; shows QR & 10m timer)
    U->>BCH: User sends BCH to user.walletAddress
    ZMQ-->>PAY: rawtx event matching user.walletAddress
    PAY->>PAY: Append txid to payment.txs[], set user.lastPaymentTime = Date.now()
    loop Every 30 seconds (TimerControllers.reviewPayments)
      PAY->>BCH: Check balance of m/44'/245'/0'/0/<walletIndex>
      alt balance >= priceSats * 0.98 (2% tolerance)
        PAY->>BCH: sendAll(config.receiverAddress) — sweep full balance to treasury
        PAY->>PAPI: POST /users/credit/add { userId: user.pearsonId, qty: creditsQuantity } (Admin JWT)
        PAY->>PAY: Set payment.status = 'completed', user.lastReviewTime = Date.now()
      end
    end
    U->>PAY: Next 5s poll sees lastPaymentTime <= lastReviewTime → triggers credit refresh on pearson-api
  end
```

---

## Flow 6: Collections, Galleries, Public Gallery & Sharable / Embed Viewing

```mermaid
sequenceDiagram
  autonumber
  participant OWN as Creator (token-tiger-v1 / CLI)
  participant PAPI as pearson-api (:5001)
  participant VIEW as Public Viewer (collector-spa / embed-app)
  participant BCH as free-bch.fullstack.cash
  participant GW as IPFS Gateway (files.tokentiger.com)

  Note over OWN,PAPI: A. Creating & Populating a Sharable Collection
  OWN->>PAPI: POST /users/share/nft/create { sharableCollection: { collectionLabel } }
  PAPI-->>OWN: 200 { user } (new entry in nftSharedCollections[] with publicId & slpAddress)
  OWN->>PAPI: POST /token/export/project { projectId, tokenId, slpAddress: sharable.slpAddress }
  PAPI-->>OWN: 200 { txid } (0.1 credit deducted)
  opt Reorder Tokens via Drag & Drop (Web)
    OWN->>PAPI: POST /token/sort { publicId, tokens: [{ tokenId, sortNum: 0..n-1 }] }
  end

  Note over OWN,PAPI: B. Submitting to Public Gallery
  OWN->>PAPI: POST /gallery/nft/add { tokenData: { tokenId, galleryId: INBOX_GALLERY } }
  Note right of PAPI: Ops manually runs util/gallery/move-token.js<br/>to promote from INBOX_GALLERY → PUBLIC_GALLERY

  Note over VIEW,GW: C. Viewing Sharable Collection (Zero Auth Required)
  VIEW->>PAPI: GET /users/share/nft/:userId/:publicId
  PAPI-->>VIEW: { collectionLabel, bchAddress, slpAddress, tokens: [{ tokenId, sortNum, ... }] }
  opt collector-spa also queries live UTXOs directly via minimal-slp-wallet
    VIEW->>BCH: getTokens(slpAddress)
  end
  VIEW->>PAPI: POST /token/data { tokenIds: [...] }
  PAPI-->>VIEW: { result: [TokenData with mutableDataCid, immutableDataCid, icon, ...] }
  VIEW->>GW: GET /ipfs/view/<mutableDataCid>/data.json & GET /ipfs/view/<iconCid>
  GW-->>VIEW: Render token cards, Markdown/PDF/media, and optional "Buy" link → token-tiger-v1/buy/:tokenId
```

---

## Flow 7: Telegram Chat-Bot, OpenAI Studio & Marketplace / Macro Features

### 7.1 Marketplace Buy & NFT Replication (`POST /token/sell`, `POST /macro/buy`, `POST /macro/replicate`)
```mermaid
sequenceDiagram
  autonumber
  participant S as Seller (Web)
  participant B as Buyer (Web /buy/:id)
  participant PAPI as pearson-api (:5001)
  participant BCH as BCH / SLP & IPFS

  S->>PAPI: POST /token/sell { tokenId, price, publicId?, saleType: 'original'|'copies', maxCopiesToSell? }
  PAPI->>BCH: Update token mutable data.json with marketData { onSale: true, price, sellerId, saleType }
  PAPI-->>S: 200 { result }

  B->>PAPI: POST /token/data { tokenIds: [tokenId] }
  B->>PAPI: POST /macro/buy { tokenId, destAddr }
  PAPI->>PAPI: Validate onSale, seller !== buyer, buyer.credit.available >= price + MARKET_FEE (1)
  alt saleType === 'original'
    PAPI->>BCH: exportSharableToken() → send original NFT to destAddr; set onSale = false
  else saleType === 'copies'
    PAPI->>BCH: Internal replicate() → fetch IPFS files, create new metadata, mint copy with replicatedFrom: tokenId
    PAPI->>BCH: Decrement remainingCopiesToSell (set onSale = false at 0)
  end
  PAPI->>PAPI: Debit buyer (price + 1 credit), credit seller (+price), append marketData.history
  PAPI-->>B: 200 { success: true, txid, price }
```

### 7.2 OpenAI Studio (Dormant)
- `token-tiger-v1/src/pages/studio.js` (commented out in `App.js:139`) calls `POST /openai/generate` (`{ openai: { prompt, n, size } }`) to invoke OpenAI DALL-E via `pearson-api/src/adapters/openai.js`, then calls `POST /openai/download` (`{ openai: { url } }`) to download the image onto `pearson-api/files/studio-*.png` and stream it back to the browser.

### 7.3 Telegram Chat-Bot (Disabled / Extracted)
- `pearson-api/src/controllers/chat-bot/index.js` implements a `node-telegram-bot-api` polling bot supporting `/start`, `/help`, `/login <email> <password>` (DM-only; deletes credentials in group chats), plus stub handlers for `/collections` and `/maketoken`.
- `controllers.telegramChatBot.startBot()` is commented out in `pearson-api/bin/server.js:76` because the bot was extracted into a separate repository outside this workspace.

---

## Related Pages
- [Ecosystem Overview](./ecosystem-overview.md)
- [`pearson-api` Use Cases & Business Logic](../pearson-api/use-cases-and-business-logic.md)
- [`payment-api` Overview & Architecture](../payment-api/overview-and-architecture.md)
- [Building on `pearson-api` Playbook](../guides/building-on-pearson-api.md)
