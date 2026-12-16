---
title: "Client-to-API Endpoint Usage Matrix"
scope: "clients"
repos: ["pearson-api", "payment-api", "token-tiger-v1", "token-tiger-cli-v1", "tokentiger-collector-spa", "tokentiger-embed-app"]
source_files:
  - "token-tiger-v1/src/services/auth.js"
  - "token-tiger-v1/src/services/user.js"
  - "token-tiger-v1/src/services/project.js"
  - "token-tiger-v1/src/services/payload.js"
  - "token-tiger-v1/src/services/token.js"
  - "token-tiger-v1/src/services/gallery.js"
  - "token-tiger-v1/src/services/ipfs.js"
  - "token-tiger-v1/src/services/openai.js"
  - "token-tiger-v1/src/services/payment.js"
  - "token-tiger-v1/src/components/uppy-handler.js"
  - "token-tiger-cli-v1/src/lib/tus-upload.js"
  - "token-tiger-cli-v1/src/commands/create-token.js"
  - "token-tiger-cli-v1/src/commands/create-bulk-tokens.js"
  - "tokentiger-collector-spa/src/services/token-tiger/auth.js"
  - "tokentiger-collector-spa/src/services/token-tiger/token.js"
  - "tokentiger-collector-spa/src/services/token-tiger/users.js"
  - "tokentiger-embed-app/src/services/tokenTiger.js"
  - "pearson-api/src/adapters/payment.js"
  - "payment-api/src/adapters/token-tiger.js"
tags: ["clients", "pearson-api", "payment-api", "matrix", "endpoints", "audit"]
last_verified: "2026-12-16"
---

# Client-to-API Endpoint Usage Matrix

Complete cross-reference mapping every mounted endpoint in [`pearson-api`](../pearson-api/rest-api-reference.md) (**102 REST endpoints** across 17 route groups) and [`payment-api`](../payment-api/api-and-rpc-reference.md) (**20 REST endpoints + 7 JSON-RPC methods**) to the 4 client applications and service-to-service integrations.

### Legend
- **Yes** — Actively called in production code paths
- **Dormant** — Wired in a service module, but the calling UI route/component is currently disabled or unused
- **Internal** — Called service-to-service (`pearson-api` ↔ `payment-api`) or by `pearson-api` Telegram chatbot / ops tooling
- **—** — Not called by that consumer

---

## 1. `pearson-api` REST Endpoints (102 Total)

### `/auth` (2)
| Method & Path | `token-tiger-v1` | `token-tiger-cli-v1` | `collector-spa` | `embed-app` | Internal / S2S | Notes |
|---|---|---|---|---|---|---|
| `POST /auth` | Yes | Yes | Dormant | — | `payment-api` (admin token) | Primary login across ecosystem |
| `GET /auth/expiration` | Yes | — | Dormant | — | — | Session TTL check on app boot |

### `/users` (18)
| Method & Path | `token-tiger-v1` | `token-tiger-cli-v1` | `collector-spa` | `embed-app` | Internal / S2S | Notes |
|---|---|---|---|---|---|---|
| `POST /users` | Yes | Yes | Dormant | — | — | User registration |
| `POST /users/share` | — | — | — | — | — | Legacy NDA/payload sharing (unused) |
| `GET /users` | Yes | — | — | — | — | Used by `pages/gallery.js` to map `ownerId -> username` |
| `GET /users/count` | — | — | — | — | — | Public metric (unused by clients) |
| `GET /users/:id` | Yes | Yes | — | — | — | Profile & credit refresh |
| `PUT /users/:id` | Yes | — | Dormant | — | — | Profile, password, and `tosVersion` update |
| `DELETE /users/:id` | — | — | — | — | — | Admin/self deletion (unused by clients) |
| `GET /users/resetpassword/:email` | Yes | — | Dormant | — | — | Password reset email trigger |
| `GET /users/addr/:id` | Yes | — | — | — | — | User's BCH + SLP addresses |
| `POST /users/share/nft/create` | Yes | Yes | — | — | — | Create sharable collection |
| `GET /users/share/nft/collections` | Yes | Yes | — | — | — | List user's sharable collections |
| `GET /users/share/nft/tokens/:publicId` | Yes | Yes | — | Dormant | — | Auth-gated sharable token list |
| `GET /users/share/nft/:userId/:publicId` | — | — | Yes | Yes | — | **Public** sharable collection lookup (viewer apps) |
| `POST /users/share/nft/update` | Yes | — | — | — | — | Rename / hide / customize sharable collection |
| `POST /users/credit/load` | Yes | — | — | — | — | Claim free starter credits |
| `GET /users/email/verification` | Yes | — | — | — | — | Send verification code email |
| `POST /users/email/verification` | Yes | — | — | — | — | Submit verification code |
| `POST /users/credit/add` | — | — | — | — | `payment-api` (Admin JWT) | Credit top-up after BCH/Stripe payment |

### `/shadow-users` (6)
| Method & Path | `token-tiger-v1` | `token-tiger-cli-v1` | `collector-spa` | `embed-app` | Internal / S2S | Notes |
|---|---|---|---|---|---|---|
| `POST /shadow-users` | — | — | — | — | — | Legacy NDA/shadow-user flow (unused by clients) |
| `POST /shadow-users/share` | — | — | — | — | — | Unused |
| `GET /shadow-users` | — | — | — | — | — | Unused |
| `GET /shadow-users/:id` | — | — | — | — | — | Unused |
| `PUT /shadow-users/:id` | — | — | — | — | — | Unused |
| `DELETE /shadow-users/:id` | — | — | — | — | — | Unused |

### `/projects` (7)
| Method & Path | `token-tiger-v1` | `token-tiger-cli-v1` | `collector-spa` | `embed-app` | Internal / S2S | Notes |
|---|---|---|---|---|---|---|
| `POST /projects` | Yes | Yes | — | — | — | Create Type-1 or Type-65 collection |
| `GET /projects` | Yes | Yes | — | — | — | List projects |
| `GET /projects/public` | Yes | — | — | — | — | List public collections |
| `GET /projects/:id` | Yes | — | — | — | — | Fetch single project |
| `PUT /projects/:id` | Yes | — | — | — | — | Update/hide/customize project |
| `DELETE /projects/:id` | — | — | — | — | — | Admin-only (unused by clients) |
| `GET /projects/ndas/:id` | — | — | — | — | — | Legacy NDA metadatas (unused) |

### `/metadatas` (13)
| Method & Path | `token-tiger-v1` | `token-tiger-cli-v1` | `collector-spa` | `embed-app` | Internal / S2S | Notes |
|---|---|---|---|---|---|---|
| `POST /metadatas` | — | — | — | — | — | Replaced by `POST /macro/metadata` & bulk pipeline |
| `POST /metadatas/byid` | — | — | — | — | — | Unused |
| `GET /metadatas` | — | — | — | — | — | Unused |
| `GET /metadatas/check` | — | — | — | — | — | Public wallet-funds health check (unused by clients) |
| `GET /metadatas/:id` | — | — | — | — | — | Unused |
| `PUT /metadatas/:id` | — | — | — | — | — | Unused |
| `DELETE /metadatas/:id` | — | — | — | — | — | Admin-only (unused) |
| `GET /metadatas/byproject/:id` | Yes | — | — | — | — | Legacy payload listing (`services/payload.js`) |
| `GET /metadatas/download/:id` | Yes | — | — | — | — | Decrypt & stream ZIP on redeem / `/downloads` |
| `GET /metadatas/showFiles/:id` | Yes | — | — | — | — | Stream viewable file on `/view/:id` |
| `POST /metadatas/icon` | — | — | — | — | — | Unused (mutable icon updates go through `/token/update/mutable`) |
| `GET /metadatas/icon/:id` | — | — | — | — | — | Unused |
| `GET /metadatas/bytoken/:id` | Yes | — | — | — | — | Resolve `metadataId` from `tokenId` on `/view/:id` |

### `/token` (18)
| Method & Path | `token-tiger-v1` | `token-tiger-cli-v1` | `collector-spa` | `embed-app` | Internal / S2S | Notes |
|---|---|---|---|---|---|---|
| `POST /token/tokenize-payload` | Yes | Yes | — | — | — | Sync mint (fungible, Type-65, CLI `create-token`) |
| `POST /token/user-tokens` | Yes | — | — | — | — | Tokens in user's personal wallet |
| `POST /token/project-tokens` | Yes | Yes | — | — | — | Tokens held in a project collection |
| `POST /token/export/project` | Yes | Yes | — | — | — | Send token from project to SLP address or sharable |
| `POST /token/export/user` | Yes | — | — | — | — | Send token from user wallet |
| `POST /token/export/sharable` | Yes | Yes | — | — | — | Send (or burn) token from sharable collection |
| `POST /token/redeem` | — | — | — | — | — | Unused (`token-tiger-v1` downloads then calls `/burn/*`) |
| `POST /token/data` | Yes | — | Yes | Yes | — | **Public** batch token + mutable/immutable hydration |
| `POST /token/burn/project` | Yes | — | — | — | — | Burn token inside project |
| `POST /token/burn/user` | Yes | — | — | — | — | Burn token inside user wallet |
| `GET /token/icon/:id` | Yes | — | — | — | — | Fetch icon URL for gallery/dashboard cards |
| `GET /token/info/:id` | Yes | — | — | — | — | Mongo `Token` doc (used by `/editor` & `/buy`) |
| `GET /token/details/:id` | — | — | — | — | — | Public single-token details (unused by current clients) |
| `POST /token/update/mutable` | Yes | — | — | — | — | Update mutable JSON / icon via `/editor` |
| `POST /token/sell` | Yes | — | — | — | — | List token or copies for credit sale |
| `POST /token/sell/cancel` | Yes | — | — | — | — | Cancel marketplace listing |
| `POST /token/sort` | Yes | — | — | — | — | Persist drag-and-drop sort order |
| `POST /token/sort/order` | Yes | — | — | — | — | Fetch persisted sort numbers for token IDs |

### `/macro` (8)
| Method & Path | `token-tiger-v1` | `token-tiger-cli-v1` | `collector-spa` | `embed-app` | Internal / S2S | Notes |
|---|---|---|---|---|---|---|
| `POST /macro/metadata` | Yes | Yes | — | — | — | Sync metadata + IPFS/PSFFPP + Memo tx |
| `GET /macro/proof/:id` | — | — | — | — | — | SHA-256 blockchain/IPFS proof check (unused) |
| `POST /macro/replicate` | Yes | — | — | — | — | Replicate NFT from `/editor` (note: missing auth middleware!) |
| `POST /macro/buy` | Yes | — | — | — | — | Buy listed token or replica copy with credits |
| `POST /macro/payload/bulk` | Yes | Yes | — | — | — | Create async bulk tokenization batch (also used by web single Type-1 NFT!) |
| `POST /macro/payload/bulk/:batchId/items` | Yes | Yes | — | — | — | Append items to existing batch |
| `GET /macro/payload/bulk/user/:userId` | Yes | Yes | — | — | — | Poll user's bulk batches & jobs |
| `GET /macro/payload/bulk/:batchId` | Yes | Yes | — | — | — | Poll single batch details |

### `/gallery` (7)
| Method & Path | `token-tiger-v1` | `token-tiger-cli-v1` | `collector-spa` | `embed-app` | Internal / S2S | Notes |
|---|---|---|---|---|---|---|
| `POST /gallery` | — | — | — | — | — | Create gallery (ops/admin setup only) |
| `GET /gallery` | — | — | — | — | — | List galleries (unused by clients) |
| `GET /gallery/:id` | Yes | — | — | — | — | Public gallery & inbox availability probe |
| `PUT /gallery/:id` | — | — | — | — | — | Unused |
| `DELETE /gallery/:id` | — | — | — | — | — | Admin-only (unused) |
| `POST /gallery/nft/add` | Yes | Yes | — | — | — | Feature NFT in inbox/public gallery |
| `POST /gallery/nft/remove` | — | — | — | — | — | Unused by clients (moderated via Telegram/admin) |

### `/files`, `/ipfs`, `/hash`, `/openai`, `/tos`, `/chats`, `/lists`, `/contact`, `/logapi` (23)
| Method & Path | `token-tiger-v1` | `token-tiger-cli-v1` | `collector-spa` | `embed-app` | Internal / S2S | Notes |
|---|---|---|---|---|---|---|
| `POST /files` | Yes | Yes | — | — | — | TUS upload creation |
| `PATCH /files/:id` | Yes | Yes | — | — | — | TUS chunk upload & finalize |
| `POST /ipfs/pin` | — | — | — | — | — | Direct Helia pin (unused by clients) |
| `POST /ipfs/psffpp` | Yes | — | — | — | — | Used by `/editor` templates to pin blog images to PSFFPP |
| `POST /hash` | — | — | — | — | — | Unused |
| `GET /hash/sha256/:id` | — | — | — | — | — | Unused |
| `POST /openai/generate` | Dormant | — | — | — | — | Only referenced by commented-out `/studio` route |
| `POST /openai/download` | Dormant | — | — | — | — | Only referenced by commented-out `/studio` route |
| `GET /tos/version` | Yes | — | — | — | — | Clickwrap version check on login |
| `GET /tos/content` | Yes | — | — | — | — | Clickwrap HTML content |
| `POST /chats` | — | — | — | — | — | Unused (legacy Pearson messaging) |
| `GET /chats` | — | — | — | — | — | Unused |
| `GET /chats/:id` | — | — | — | — | — | Unused |
| `PUT /chats/:id` | — | — | — | — | — | Unused |
| `DELETE /chats/:id` | — | — | — | — | — | Unused |
| `POST /lists` | — | — | — | — | — | Unused (and buggy: ignores body) |
| `GET /lists` | — | — | — | — | — | Unused |
| `GET /lists/:id` | — | — | — | — | — | Unused |
| `PUT /lists/:id` | — | — | — | — | — | Unused |
| `DELETE /lists/:id` | — | — | — | — | — | Unused |
| `POST /contact/email` | — | — | — | — | — | Unused |
| `POST /contact/us` | Yes | — | — | — | — | Support contact form (`/contact`) |
| `POST /logapi` | — | — | — | — | Ops | Password-gated Winston log retrieval |

---

## 2. `payment-api` REST & JSON-RPC Endpoints (20 REST + 7 JSON-RPC)

### REST Endpoints (20)
| Method & Path | `token-tiger-v1` | `pearson-api` (S2S) | Other Clients | Notes |
|---|---|---|---|---|
| `POST /auth` | Yes | — | — | Auto-login using `{ email, password: pearsonUser._id }` |
| `POST /users` | — | Yes | — | Provisioned automatically on `pearson-api` signup |
| `GET /users` | — | — | — | Unused |
| `GET /users/:id` | — | — | — | Unused |
| `GET /users/address/:id` | Yes | — | — | Polled every 5s during BCH payment flow (`id = pearsonId`) |
| `PUT /users/:id` | — | — | — | Unused |
| `DELETE /users/:id` | — | — | — | Unused |
| `POST /payments` | Yes | — | — | Create Stripe (embedded) or Blockchain payment |
| `GET /payments` | Yes | — | — | Find active `'in-process'` payment for user |
| `GET /payments/:id` | — | — | — | Unused |
| `PUT /payments/cancel/:id` | Yes | — | — | Cancel Stripe payment or expired BCH payment |
| `DELETE /payments/:id` | Yes | — | — | Hard-delete cancelled BCH payment (`handleCancelBch`) |
| `POST /payments/stripe/verify/:id` | Yes | — | — | Finalize Stripe payment & trigger `pearson-api` credit add |
| `GET /ipfs` | — | — | — | Ops/diagnostics only |
| `POST /ipfs/peers` | — | — | — | Ops/diagnostics only |
| `POST /ipfs/relays` | — | — | — | Ops/diagnostics only |
| `POST /ipfs/connect` | — | — | — | Ops/diagnostics only |
| `GET /ipfs/node` | — | — | — | Ops/diagnostics only |
| `POST /contact/email` | — | — | — | Unused |
| `POST /logs` | — | — | — | Ops log viewer |

### JSON-RPC over IPFS Methods (7)
| Method / Endpoint | Consumers | Notes |
|---|---|---|
| `about`, `auth/authUser`, `users/{createUser,getAllUsers,getUser,updateUser,deleteUser}` | **None** in workspace | Inherited from PSF `ipfs-service-provider` boilerplate; no payment methods exposed over JSON-RPC. |

---

## 3. Summary Counts

| Consumer | Active `pearson-api` Endpoints | Dormant `pearson-api` | Active `payment-api` Endpoints |
|---|---|---|---|
| `token-tiger-v1` | **55** | 2 (`/openai/*`) | **7** |
| `token-tiger-cli-v1` | **20** | 0 | 0 |
| `tokentiger-collector-spa` | **2** | 5 (`/auth/*`, `/users/*`) | 0 |
| `tokentiger-embed-app` | **2** | 1 (`/users/share/nft/tokens/:publicId`) | 0 |
| Service-to-Service (`pearson-api` ↔ `payment-api`) | **2** (`POST /auth`, `POST /users/credit/add`) | 0 | **1** (`POST /users`) |
| **Unused / Ops-only** | **42** of 102 | — | **12** REST + **7** JSON-RPC |
