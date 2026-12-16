---
title: "Ecosystem Overview & System Map"
scope: "architecture"
repos: ["pearson-api", "payment-api", "token-tiger-v1", "token-tiger-cli-v1", "tokentiger-collector-spa", "tokentiger-embed-app"]
source_files:
  - "pearson-api/bin/server.js"
  - "pearson-api/config/env/common.js"
  - "payment-api/bin/server.js"
  - "payment-api/config/env/common.js"
  - "token-tiger-v1/package.json"
  - "token-tiger-cli-v1/package.json"
  - "tokentiger-collector-spa/package.json"
  - "tokentiger-embed-app/package.json"
tags: ["architecture", "ecosystem", "topology", "ports", "protocols", "ipfs", "bch", "slp"]
last_verified: "2026-12-16"
---

# Ecosystem Overview & System Map

The **Pearson / Token Tiger** ecosystem is a 6-repository platform for creating, pinning, minting, managing, buying/selling, and publicly sharing **Bitcoin Cash (BCH) SLP Type-1 & Type-65 tokens/NFTs** backed by IPFS/PSFFPP/P2WDB file storage.

**[`pearson-api`](../pearson-api/overview.md)** is the central heart of the entire system: every user account, wallet mnemonic, collection (`Project` & `SharableCollection`), file payload (`Metadata`), SLP minting job (`BulkPayload` & `Token`), gallery, and credit balance lives there.

---

## 1. Repository Inventory

| Repository | Role | Tech Stack | Default Port / Target | Consumes |
|---|---|---|---|---|
| [`pearson-api`](../pearson-api/overview.md) | **Core Backend (Heart)** — Auth, wallets, TUS uploads, AES encryption, IPFS/Helia/PSFFPP/P2WDB, BCH/SLP minting & mutable data, bulk worker, galleries, marketplace, credits | Node.js (CJS + `.mjs` Helia), Koa 2, Mongoose 5, Helia 2 / js-ipfs, `@psf/bch-js`, `minimal-slp-wallet`, `slp-mutable-data`, `psffpp`, `p2wdb`, `tus-node-server`, OpenAI | HTTP `:5001` (`PORT`), MongoDB `:27017` | MongoDB, `payment-api`, FullStack.cash / consumer-api, PSFFPP/P2WDB peers, SMTP, OpenAI, (disabled) Telegram |
| [`payment-api`](../payment-api/overview-and-architecture.md) | **Billing & Credits Microservice** — BCH (HD deposit addresses + ZMQ watcher + treasury sweep) and Stripe (Embedded PaymentIntents & Hosted Checkout) credit purchases | Node.js (ESM), Koa 2, Mongoose 5, Stripe SDK v17, `zeromq`, Helia 4 + `helia-coord` (JSON-RPC) | HTTP `:5020` (`PORT`, Docker `:5010`), libp2p TCP `:4001` / WS `:4003` | MongoDB, `pearson-api` (Admin JWT), BCH full-node ZMQ, Stripe API, FullStack.cash |
| [`token-tiger-v1`](../clients/token-tiger-v1.md) | **Flagship Web App** — Full studio UI for minting (single/bulk/fungible/Type-65), collections & DnD sorting, mutable JSON/Markdown editor, marketplace `/buy/:id`, redeem/burn, credits checkout, public gallery | React 18, Redux Toolkit, CRACO, Uppy/TUS, Stripe Elements, Monaco, OverType, `react-pdf`, i18next (`en`/`es`) | Dev `:3000` (static SPA) | `pearson-api` (55 active + 2 dormant routes), `payment-api` (7 routes), IPFS Gateway, Stripe.js |
| [`token-tiger-cli-v1`](../clients/token-tiger-cli-v1.md) | **Developer & AI-Agent CLI** — 14 Commander commands for scripted/headless auth, projects, sharables, single & bulk minting, batch polling, and token transfers + embedded `skills/token-tiger-cli/` skill docs | Node.js (ESM), Commander 12, `tus-js-client`, Axios, `cli-table`, local session file `user-data/user.json` | CLI (`node token-tiger-cli.js` / `token-tiger`) | `pearson-api` (20 routes) |
| [`tokentiger-collector-spa`](../clients/tokentiger-collector-spa.md) | **Collector & Mobile Viewer SPA** — Public sharable collection viewer (`share.tokentiger.com`) with optional Android APK packaging and direct BCH consumer-api hydration | React 18, CRA, React-Bootstrap, Capacitor (Android), browser-bundled `minimal-slp-wallet.min.js` | CRA static SPA / Android WebView | `pearson-api` (2 active + 5 dormant routes), FullStack.cash consumer-api (`free-bch.fullstack.cash`), IPFS Gateway, links to `token-tiger-v1` `/buy/:id` |
| [`tokentiger-embed-app`](../clients/tokentiger-embed-app.md) | **Embeddable / White-Label Viewer** — Zero-auth static React 19 app configured via root `config.json` (copied to `src/config.json`) to render curated collections/tokens inside iframes or custom domains | React 19, CRA (`react-scripts` 5), React Router 7, Bootstrap 5 | CRA static bundle | `pearson-api` (2 active + 1 dormant routes), IPFS Gateway, links to `token-tiger-v1` `/buy/:id` |

---

## 2. System Architecture Diagram

```mermaid
flowchart TB
  subgraph Clients["Client Applications"]
    WEB["token-tiger-v1\n(React 18 + Redux + Uppy + Stripe)"]
    CLI["token-tiger-cli-v1\n(Node Commander CLI + Agent Skills)"]
    SPA["tokentiger-collector-spa\n(React 18 + Capacitor Android)"]
    EMB["tokentiger-embed-app\n(React 19 + build-time config.json)"]
  end

  subgraph Core["Core Services"]
    PAPI["pearson-api\nKoa REST :5001\nTUS /files • 17 Route Groups\n4 Timers (15s Bulk Worker)"]
    PAY["payment-api\nKoa REST :5020 + IPFS JSON-RPC\n30s BCH Sweep • 6h JWT Renew"]
  end

  subgraph Storage["Databases & P2P Storage"]
    MONGO_P[("MongoDB\npearson-server-{dev,prod,test}\n9 Collections")]
    MONGO_PAY[("MongoDB\npayment-api / ipfs-service-prod\n2 Collections")]
    IPFS["Embedded Helia / js-ipfs\n+ Staging Server (stage-file.tokentiger.com)\n+ Public Gateway (files.tokentiger.com)"]
  end

  subgraph External["Blockchain & Third-Party Services"]
    BCH["Bitcoin Cash / SLP Network\nFullStack.cash API / free-bch.fullstack.cash"]
    ZMQ["BCH Full Node ZMQ\n(rawtx / rawblock)"]
    PSF["PSFFPP & P2WDB Pinning Peers\n(OP_RETURN Pin Claims)"]
    STRIPE["Stripe API\n(PaymentIntents & Checkout)"]
    SMTP["SMTP Server\n(Nodemailer)"]
    OAI["OpenAI API\n(DALL-E — dormant)"]
    TG["Telegram Bot API\n(disabled; moved out)"]
  end

  WEB -- "REST + TUS (JWT)" --> PAPI
  WEB -- "REST (JWT)" --> PAY
  WEB -- "CardElement / confirmCardPayment" --> STRIPE
  WEB -- "GET /ipfs/view/*" --> IPFS

  CLI -- "REST + TUS (JWT)" --> PAPI

  SPA -- "Public REST (2 endpoints)" --> PAPI
  SPA -- "minimal-slp-wallet (web3)" --> BCH
  SPA -- "GET /ipfs/view/*" --> IPFS

  EMB -- "Public REST (2 endpoints)" --> PAPI
  EMB -- "GET /ipfs/view/* & /ipfs/download/*" --> IPFS

  PAPI -- "POST /users (on signup)" --> PAY
  PAY -- "POST /auth & POST /users/credit/add\n(Admin JWT)" --> PAPI

  PAPI --> MONGO_P
  PAY --> MONGO_PAY

  PAPI --> IPFS
  PAPI --> PSF
  PAPI --> BCH
  PAPI --> SMTP
  PAPI -. "disabled/dormant" .-> OAI
  PAPI -. "disabled" .-> TG

  PAY --> STRIPE
  PAY --> ZMQ
  PAY --> BCH
  PAY --> IPFS
```

---

## 3. Protocol & Data Flow Matrix

| Boundary | Protocol | Auth Mechanism | Notes |
|---|---|---|---|
| Web/CLI → `pearson-api` REST | HTTP/JSON (`:5001`) | `Authorization: Bearer <jwt>` (24h expiry) | Public exceptions: `/auth`, `POST /users`, `/users/count`, `/users/resetpassword/:email`, `/users/share/nft/:userId/:publicId`, `/token/data`, `/token/details/:id`, `/metadatas/check`, `/contact/*`, `/files` (TUS), plus buggy unauth routes (`/macro/replicate`, `/openai/download`) |
| Web/CLI → `pearson-api` File Upload | TUS v1.0.0 (`POST /files`, `PATCH /files/:id`) | **None** | Files written to `pearson-api/files/<sanitized-name>` (spaces replaced by `-`) |
| Web → `payment-api` REST | HTTP/JSON (`:5020`) | `Authorization: Bearer <jwt>` (no expiry) | Auto-login uses `password = pearsonUser._id`; `GET /users/address/:pearsonId` is public |
| `pearson-api` → `payment-api` | HTTP/JSON | Public (`POST /users`) | Triggered during `UserLib.createUser()` |
| `payment-api` → `pearson-api` | HTTP/JSON | Admin Bearer JWT (renewed every 6h) | Credits users via `POST /users/credit/add` |
| `pearson-api` → IPFS / PSFFPP / P2WDB | libp2p (Helia/js-ipfs) + HTTP (`stage-file.tokentiger.com`) + BCH OP_RETURN | BCH WIFs (`WIF`, `PIN_QUEUE_WIF`, `PSFFPP_WIF`) | Controlled by feature flags `USE_HELIA`, `USE_PSFFPP`, `USE_P2WDB` |
| `pearson-api` / `collector-spa` → BCH/SLP | HTTPS (`api.fullstack.cash/v5/` or `free-bch.fullstack.cash`) | FullStack.cash JWT (`jwt-bch-lib`) or free web3 consumer-api | Used for UTXO queries, broadcasting Memo/SLP genesis/mutable updates, and token hydration |
| `payment-api` → BCH Full Node | ZeroMQ (`tcp://ZMQIP:ZMQPORT`) | Network-level | Subscribes to `raw` (`rawtx` / `rawblock`) for instant deposit detection |
| Clients → IPFS Gateway | HTTPS (`files.tokentiger.com/ipfs/view/<cid>` & `/ipfs/download/<cid>`) | Public | Serves thumbnails, public files, and SLP mutable/immutable `data.json` |
| `payment-api` JSON-RPC | IPFS/libp2p Gossipsub + Encrypted Private Messages (`helia-coord`) | `params.apiToken` (JWT) + per-peer rate limit (60/min) | Exposes `about`, `auth`, `users` only (no payment RPC methods; unused by workspace clients) |

---

## 4. Shared External Dependencies & Coupling Points

1. **Public IPFS Gateway (`https://files.tokentiger.com/ipfs/view/<cid>`):**
   - Configured via `GATEWAY` (`pearson-api`), `REACT_APP_IPFS_GATEWAY` (`token-tiger-v1`, `tokentiger-collector-spa`, and `tokentiger-embed-app`).
   - **Hardcoding warning:** Several files in both `pearson-api` (`macro/controller.js:292`, `token-use-cases.js:939`) and `token-tiger-v1` (`components/download.js:151`, `pages/editor.js:751,813`) hardcode `https://files.tokentiger.com/ipfs/view` directly rather than reading env config.
2. **Staging Upload Server (`https://stage-file.tokentiger.com`):**
   - Used by `pearson-api/src/adapters/psffpp.js` (`IPFS_STAGE_SERVER`) to stage files before writing a PSFFPP OP_RETURN pin claim on Bitcoin Cash.
3. **Custodial Wallet Model:**
   - Every `User`, `Project`, and `SharableCollection` in `pearson-api` owns a server-custodied BCH/SLP mnemonic or WIF stored in MongoDB. `pearson-api` signs and broadcasts all Memo, SLP genesis, mutable-data pointer, transfer, and burn transactions server-side, funding project wallets from the main app `WIF`.
4. **Credit Economy:**
   - Users spend off-chain credits stored on `User.credit` in `pearson-api` (`1` credit per token mint, `0.1` credit per mutable update or token export, plus marketplace `price` + `1` credit platform `MARKET_FEE`). Credits are topped up via free starter claims (`POST /users/credit/load`) or fiat/BCH purchases through `payment-api`.

---

## Related Pages
- [Canonical Domain Glossary](./glossary.md)
- [Authentication & Security Architecture](./auth-and-security.md)
- [End-to-End Flows](./end-to-end-flows.md)
- [Endpoint Usage Matrix](../clients/endpoint-usage-matrix.md)
- [Building on `pearson-api` Playbook](../guides/building-on-pearson-api.md)
