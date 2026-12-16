---
title: "Pearson / Token Tiger Engineering Wiki — Master Index"
scope: "architecture"
repos: ["pearson-api", "payment-api", "token-tiger-v1", "token-tiger-cli-v1", "tokentiger-collector-spa", "tokentiger-embed-app"]
source_files: []
tags: ["index", "llms-txt", "navigation", "routing-table"]
last_verified: "2026-12-16"
---

# Pearson / Token Tiger Engineering Wiki — Master Index

Fast routing map for LLMs and engineers entering this workspace. Start here to jump straight to the exact specification, schema, endpoint, or client pattern you need.

---

## Quick Lookup ("If You Need X, Read Y")

| If you need to... | Read this page |
|---|---|
| Understand how all 6 repos, databases, IPFS, BCH, and Stripe fit together | [Ecosystem Overview](./architecture/ecosystem-overview.md) |
| Look up exact domain terms (Project vs Sharable vs Gallery, PSFFPP, Type-65, BulkPayload) | [Canonical Domain Glossary](./architecture/glossary.md) |
| Trace an end-to-end flow (auth, TUS upload, minting, bulk queue, payments, embed viewer) | [End-to-End System Flows](./architecture/end-to-end-flows.md) |
| Design a new app or write a feature spec on `pearson-api` | [Building on `pearson-api` Playbook](./guides/building-on-pearson-api.md) |
| Check auth layers, JWTs, encryption, CORS, ToS, or known security vulnerabilities | [Auth & Security Architecture](./architecture/auth-and-security.md) |
| Inspect `pearson-api` startup, env vars (`PEARSON_ENV`), Clean Architecture, or tests | [`pearson-api` Overview](./pearson-api/overview.md) |
| Look up any Mongoose schema field, default, index, or entity in `pearson-api` | [`pearson-api` Data Models](./pearson-api/data-models.md) |
| Look up any of the 102 `pearson-api` REST endpoints | [`pearson-api` REST API Reference](./pearson-api/rest-api-reference.md) |
| Trace credit deductions, bulk retry/refund logic, mutable updates, or sorting rules | [`pearson-api` Use Cases & Business Logic](./pearson-api/use-cases-and-business-logic.md) |
| Inspect Helia/IPFS, PSFFPP, P2WDB, BCH/SLP, TUS, encryption, or OpenAI adapters | [`pearson-api` Adapters & Integrations](./pearson-api/adapters-and-integrations.md) |
| Check timers (15s bulk worker, 3 AM reboot), disabled Telegram bot, or `util/` scripts | [`pearson-api` Chat-Bot & Background Jobs](./pearson-api/chatbot-and-background-jobs.md) |
| Avoid known bugs, doc drift, and traps before modifying or integrating `pearson-api` | [`pearson-api` Doc Drift & Quirks](./pearson-api/doc-drift-and-quirks.md) |
| Understand BCH/ZMQ sweeping, Stripe PaymentIntents/Checkout, or `payment-api` models | [`payment-api` Overview & Architecture](./payment-api/overview-and-architecture.md) |
| Look up any of the 20 `payment-api` REST routes or 7 IPFS JSON-RPC methods | [`payment-api` API & RPC Reference](./payment-api/api-and-rpc-reference.md) |
| See which clients call which backend endpoints (and which 42 routes are unused) | [Endpoint Usage Matrix](./clients/endpoint-usage-matrix.md) |
| Inspect React/Redux/Uppy/Stripe/Monaco/i18n in the flagship web app | [`token-tiger-v1` Client](./clients/token-tiger-v1.md) |
| Inspect the 14 Commander CLI commands & embedded `skills/` | [`token-tiger-cli-v1` Client](./clients/token-tiger-cli-v1.md) |
| Inspect the Capacitor Android / `share.tokentiger.com` collector SPA | [`tokentiger-collector-spa` Client](./clients/tokentiger-collector-spa.md) |
| Inspect the React 19 zero-auth `config.json` embed viewer | [`tokentiger-embed-app` Client](./clients/tokentiger-embed-app.md) |
| Update or add pages to this wiki safely | [Wiki Maintenance Rules](./MAINTENANCE.md) |

---

## Complete Page Directory (24 Wiki Pages)

### Meta & Guides
| Page | Scope | Summary & Key Symbols |
|---|---|---|
| [`INDEX.md`](./INDEX.md) | `architecture` | This master routing index (`llms.txt`-style map). |
| [`MAINTENANCE.md`](./MAINTENANCE.md) | `guides` | YAML frontmatter schema, update triggers, zero-secrets & link verification checklist, conflict resolution. |
| [`guides/building-on-pearson-api.md`](./guides/building-on-pearson-api.md) | `guides` | Practical integration playbook: constraints, canonical recipes (auth, TUS+bulk minting, zero-auth viewer, mutable updates), env vars, and Spec Template. |

### Cross-System Architecture (`wiki/architecture/`)
| Page | Scope | Summary & Key Symbols |
|---|---|---|
| [`architecture/ecosystem-overview.md`](./architecture/ecosystem-overview.md) | `architecture` | 6-repo topology, ports (`:5001`, `:5020`, `:27017`, `:4001`), protocols, Mermaid system diagram, shared coupling points. |
| [`architecture/glossary.md`](./architecture/glossary.md) | `architecture` | Canonical definitions: User, ShadowUser, Project, SharableCollection, Metadata/Payload, Token, Type-1/Type-65, Mutable/Immutable Data, Gallery, BulkPayload, Credits, PSFFPP, P2WDB, TUS. |
| [`architecture/auth-and-security.md`](./architecture/auth-and-security.md) | `architecture` | Passport Local, 24h JWT, `Validators`, cross-service `payment-api` password link, `jwt-bch-lib`, ToS, CORS, static-IV AES encryption, consolidated security findings. |
| [`architecture/end-to-end-flows.md`](./architecture/end-to-end-flows.md) | `architecture` | 7 Mermaid sequence diagrams & traces: signup/shadow-user, TUS/IPFS/PSFFPP, single mint, bulk pipeline, Stripe/BCH payments, collections/galleries/embed, marketplace/OpenAI/Telegram. |

### `pearson-api` — Core Backend (`wiki/pearson-api/`)
| Page | Scope | Summary & Key Symbols |
|---|---|---|
| [`pearson-api/overview.md`](./pearson-api/overview.md) | `pearson-api` | Clean Architecture layers, `index.js`→`bin/server.js` lifecycle, `PEARSON_ENV`, all env vars & credit constants, `mocha`/`nyc` scripts. |
| [`pearson-api/data-models.md`](./pearson-api/data-models.md) | `pearson-api` | Complete schemas for all 9 Mongoose models (`users`, `shadow-user`, `project`, `metadata`, `token`, `bulk-payload`, `gallery`, `chat`, `list`) + 5 entities + ER diagram. |
| [`pearson-api/rest-api-reference.md`](./pearson-api/rest-api-reference.md) | `pearson-api` | Master index of all 17 route groups (102 endpoints), middleware summary, error conventions, links to sub-catalogs. |
| [`pearson-api/api/core-users-projects-metadata.md`](./pearson-api/api/core-users-projects-metadata.md) | `pearson-api` | Exhaustive endpoint specs for `/auth` (2), `/users` (18), `/shadow-users` (6), `/projects` (7), `/metadatas` (13). |
| [`pearson-api/api/tokens-macro-gallery.md`](./pearson-api/api/tokens-macro-gallery.md) | `pearson-api` | Exhaustive endpoint specs for `/token` (18), `/macro` (8), `/gallery` (7). |
| [`pearson-api/api/files-ipfs-utilities.md`](./pearson-api/api/files-ipfs-utilities.md) | `pearson-api` | Exhaustive endpoint specs for `/files` (2), `/ipfs` (2), `/hash` (2), `/openai` (2), `/tos` (2), `/chats` (5), `/lists` (5), `/contact` (2), `/logapi` (1). |
| [`pearson-api/use-cases-and-business-logic.md`](./pearson-api/use-cases-and-business-logic.md) | `pearson-api` | Deep dive into all 9 use-cases (`user`, `project`, `metadata`, `token`, `bulk-payload`, `gallery`, `ipfs`, `openai`, `tos`) + `token-sort-helper`, credit invariants, retry/refund state machine. |
| [`pearson-api/adapters-and-integrations.md`](./pearson-api/adapters-and-integrations.md) | `pearson-api` | Every adapter in `src/adapters/`: Helia, js-ipfs, PSFFPP, P2WDB, PinQueue, BCH/SLP/Memo/Wallet, TUS, AES/ZIP/Hash, `payment-api`, OpenAI, Nodemailer, Sweep, ShadowUser, FullStack.cash. |
| [`pearson-api/chatbot-and-background-jobs.md`](./pearson-api/chatbot-and-background-jobs.md) | `pearson-api` | 5 timers (`TimerControllers` + 24h shadow sweep), 3 in-memory retry queues, disabled Telegram bot (`src/controllers/chat-bot/`), 25 `util/` scripts, `database/`. |
| [`pearson-api/doc-drift-and-quirks.md`](./pearson-api/doc-drift-and-quirks.md) | `pearson-api` | Verified security bugs, functional pitfalls (`PUT /projects/:id` mnemonic wipe, `POST /macro/replicate` auth bypass, `mutableDataAdress` typo), and doc drift vs `diagram-docs/` & apidoc. |

### `payment-api` — Billing Microservice (`wiki/payment-api/`)
| Page | Scope | Summary & Key Symbols |
|---|---|---|
| [`payment-api/overview-and-architecture.md`](./payment-api/overview-and-architecture.md) | `payment-api` | ESM Clean Architecture, `SVC_ENV`, `user` & `payment` models, Stripe PaymentIntents & Checkout, BCH HD addresses + ZMQ + 30s sweep, Helia/JSON-RPC, security quirks & doc drift. |
| [`payment-api/api-and-rpc-reference.md`](./payment-api/api-and-rpc-reference.md) | `payment-api` | All 20 REST endpoints (`/auth`, `/users`, `/payments`, `/ipfs`, `/contact`, `/logs`), 7 JSON-RPC over IPFS methods, and S2S flows with `pearson-api`. |

### Client Applications (`wiki/clients/`)
| Page | Scope | Summary & Key Symbols |
|---|---|---|
| [`clients/token-tiger-v1.md`](./clients/token-tiger-v1.md) | `clients` | React 18 / Redux flagship studio: 13 routes, 5 Redux slices, Uppy/TUS thumbnailing, single-via-bulk & batch minting, Stripe & BCH modals, Monaco/OverType/PDF viewers, i18n, bugs. |
| [`clients/token-tiger-cli-v1.md`](./clients/token-tiger-cli-v1.md) | `clients` | Node/Commander CLI: all 14 commands (`info`, `login`, `create-user`, `check-balance`, `create-collection`, `create-sharable-collection`, `show-collections`, `show-collection-tokens`, `export-token`, `create-token`, `create-bulk-tokens`, `append-bulk-tokens`, `show-bulk-batch`, `show-bulk-jobs`), `user-data/user.json`, `skills/token-tiger-cli/`. |
| [`clients/tokentiger-collector-spa.md`](./clients/tokentiger-collector-spa.md) | `clients` | React 18 + CRA + Capacitor Android SPA (`share.tokentiger.com`): direct `window.SlpWallet` (`consumer-api`) hydration + 2 active `pearson-api` endpoints + dormant auth services. |
| [`clients/tokentiger-embed-app.md`](./clients/tokentiger-embed-app.md) | `clients` | React 19 + CRA embeddable viewer: root `config.json` (`copy-config`) pattern, `HomePage`/`CollectionPage`/`TokenInfo`, 2 public `pearson-api` routes + IPFS gateway. |
| [`clients/endpoint-usage-matrix.md`](./clients/endpoint-usage-matrix.md) | `clients` | Complete cross-reference of all 102 `pearson-api` + 20 `payment-api` REST + 7 JSON-RPC endpoints across all 4 clients and service-to-service callers. |
