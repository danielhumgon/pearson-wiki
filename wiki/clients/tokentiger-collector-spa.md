---
title: "Client: tokentiger-collector-spa"
scope: "clients"
repos: ["tokentiger-collector-spa", "pearson-api"]
source_files:
  - "tokentiger-collector-spa/package.json"
  - "tokentiger-collector-spa/capacitor.config.ts"
  - "tokentiger-collector-spa/src/index.js"
  - "tokentiger-collector-spa/src/App.js"
  - "tokentiger-collector-spa/src/config/index.js"
  - "tokentiger-collector-spa/src/hooks/global-state.js"
  - "tokentiger-collector-spa/src/services/async-load.js"
  - "tokentiger-collector-spa/src/services/gist-servers.js"
  - "tokentiger-collector-spa/src/services/token-tiger/auth.js"
  - "tokentiger-collector-spa/src/services/token-tiger/token.js"
  - "tokentiger-collector-spa/src/services/token-tiger/users.js"
  - "tokentiger-collector-spa/src/components/load-scripts.js"
  - "tokentiger-collector-spa/src/components/app-body/index.js"
  - "tokentiger-collector-spa/src/components/get-nfts/index.js"
  - "tokentiger-collector-spa/src/components/get-nfts/demo.js"
  - "tokentiger-collector-spa/src/components/token-tiger/sharedTokenCard.js"
  - "tokentiger-collector-spa/src/components/token-tiger/token-info.js"
  - "tokentiger-collector-spa/src/components/MarkdownFormat.js"
  - "tokentiger-collector-spa/src/components/footer/get-cid.js"
tags: ["client", "react", "capacitor", "slp", "mutable-data", "sharable-collection", "pearson-api"]
last_verified: "2026-12-16"
---

# Client: `tokentiger-collector-spa`

`tokentiger-collector-spa` (package name `nft-collection`, forked from PSF's `nft-collection` SPA) is a **React 18 + Capacitor (Android)** Single Page Application that serves as the **Sharable Collection Viewer** (`share.tokentiger.com`). Given a sharable link `/users/share/nft/:userId/:publicId`, it combines:
1. **`pearson-api`** for sharable collection metadata, token display order (`sortNum`), and hydrated SLP/market data (`POST /token/data`).
2. **Direct BCH blockchain reads** via browser-loaded `minimal-slp-wallet` (`window.SlpWallet` via `consumer-api`) to list live on-chain SLP NFTs held by the collection's `bchAddress`.
3. **IPFS HTTP Gateway** (`REACT_APP_IPFS_GATEWAY`) for fetching PS007 mutable `data.json` and downloading public payloads.

---

## 1. Tech Stack, Capacitor & Deployment

| Component | Details |
|---|---|
| Frontend | React `18.2.0`, `react-router-dom` `6.8.1`, `react-bootstrap` `2.4.0`, `bootstrap` `5.2.0`, `use-query-params`, `marked` `17.0.1`, `formik`, `react-toastify` |
| BCH / SLP Stack | Browser-bundled `public/minimal-slp-wallet.min.js` (loaded via `LoadScripts` into `window.SlpWallet`), `slp-mutable-data` `^2.3.9`, `slp-token-media`, `bch-message-lib`, `@chris.troutner/retry-queue` |
| Mobile Packaging | `@capacitor/core`, `@capacitor/cli`, `@capacitor/android`. `capacitor.config.ts`: `appId: 'com.nft-collector.app'`, `appName: 'nft-collector'`, `webDir: 'build'`, `bundledWebRuntime: false`. |
| Decentralized Publishing | `deploy/` scripts (`publish-main.js`, `publish-filecoin.js`, `publish-pinata.js`, `publish-bch.js`, `publish-gh-pages.sh`) support pushing the static build to IPFS/Filecoin and anchoring the CID on BCH (`appBchAddr` in `src/config/index.js`). |

### Environment Variables

| Env Var | Default / Usage | Where Used |
|---|---|---|
| `REACT_APP_API_URL` | _(required)_ Base URL of `pearson-api` | `src/services/token-tiger/{auth,token,users}.js` |
| `REACT_APP_IPFS_GATEWAY` | _(required)_ Gateway host for `/ipfs/view/<cid>/data.json` & `/ipfs/download/<payloadCid>` | `src/components/get-nfts/index.js:353,556`, `sharedTokenCard.js:10` |
| `REACT_APP_FRONT_URL` | Base URL of `token-tiger-v1` (used for `"Buy NFT"` → `${FRONT_URL}/buy/${tokenId}`) | `src/components/token-tiger/token-info.js:42` |
| `REACT_APP_BCH_REST_URL` | `'https://free-bch.fullstack.cash'` (overridable via `?restURL=` query param) | `src/App.js:29, 260-269` |

---

## 2. Routing & State (`src/index.js`, `src/App.js`, `src/hooks/global-state.js`)

| Route | Component | Purpose |
|---|---|---|
| `/users/share/nft/:userId/:publicId` | `Shared` (`src/App.js`) → `AppBody` → `GetNfts` | Primary sharable collection page. Supports optional `?restURL=<bchConsumerApi>` query override. |
| `/token/:tokenId` | `TokenInfoPage` (`src/components/token-tiger/token-info.js`) | Detail view for a single NFT clicked from the collection grid: carousel of `media[]` (or `tokenIconUrl`), `"Buy NFT"` link when `onSale && marketData`, and Markdown `userDataMarkdown`. |

> **Deep-Link Limitation:** `TokenInfoPage` looks up `tokensCache[tokenId]` from `GlobalContext` (`src/hooks/global-state.js`) and renders `null` if accessed directly without first visiting the collection page.

### `GlobalContext` State (`src/hooks/global-state.js`)
Caches four items in React context across route transitions between the collection view and `/token/:tokenId`:
- `tokensCache`: `{ [tokenId]: hydratedToken }`
- `walletData`: Initialized `window.SlpWallet` instance
- `serversData`: List of fallback `psf-consumer-apis` fetched from GitHub Gist (`63c5513782181f8b8ea3eb89f7cadeb6`) or hardcoded defaults
- `targetData`: Collection metadata returned by `GET /users/share/nft/:userId/:publicId`

---

## 3. Data-Loading Pipeline (`App.js` → `GetNfts`)

```mermaid
sequenceDiagram
  participant SPA as tokentiger-collector-spa
  participant API as pearson-api
  participant BCH as BCH Consumer API (free-bch)
  participant GW as IPFS Gateway

  SPA->>SPA: Load /minimal-slp-wallet.min.js → window.SlpWallet
  SPA->>BCH: initWallet(restURL) [interface: consumer-api]
  SPA->>API: GET /users/share/nft/:userId/:publicId
  API-->>SPA: { bchAddress, collectionLabel, about, tokens: [{tokenId, sortNum}] }
  SPA->>BCH: wallet.listTokens(bchAddress)
  BCH-->>SPA: On-chain SLP balances
  SPA->>SPA: Filter qty===1 && decimals===0, apply sortTokensBySortNum()
  loop RetryQueue (concurrency: 3, retryPeriod: 1000ms)
    SPA->>API: POST /token/data { tokenIds: [tokenId] }
    API-->>SPA: { result: [{ genesisData, mutableData, marketData, onSale }] }
    SPA->>GW: GET /ipfs/view/<mutableCid>/data.json
    GW-->>SPA: PS007 JSON { tokenIcon, about, fullSizedUrl, payloadCid, userData }
    SPA->>SPA: categorizeToken (65 → 'nft', type 1 qty 1 no baton → 'simple-nft', else ignore fungible)
  end
```

### Notable Behaviors
- **Persisted Ordering (`sortTokensBySortNum`, `get-nfts/index.js:32-55`):** Live tokens from `wallet.listTokens(bchAddress)` are sorted by numeric `sortNum` from `GET /users/share/nft/:userId/:publicId`; tokens without a `sortNum` preserve relative order at the end.
- **Revoked Collection Handling (`App.js:213-215`):** If `GET /users/share/nft/:userId/:publicId` returns an error response containing `'revoked'`, renders `<DeletedSharable />` instead of a generic error.
- **Public vs Private Badge (`sharedTokenCard.js:18-20, 62-64`):** Derived purely from whether `mutableData.payloadCid` is present (`Public NFT` enables the Download button → `${GATEWAY}/ipfs/download/${payloadCid}`; `Private NFT` disables Download).
- **Demo Address Filter (`src/components/get-nfts/demo.js`):** Hardcoded whitelist of 15 tokenIds applied only if `bchAddress === 'bitcoincash:qzsgnyd826c6xw5y3y4ct6q2gvf3r8fmkqfvtzn6ef'`.

---

## 4. `pearson-api` Endpoints Consumed

Service modules under `src/services/token-tiger/`:

| File | Function | Endpoint | Auth Header | Currently Active? |
|---|---|---|---|---|
| `users.js` | `getSharableCollectionData` | `GET /users/share/nft/:userId/:publicId` | Optional `Bearer` from localStorage (`TokenTigerUser`) | **Active** (`App.js:208`) |
| `token.js` | `getTokenData` | `POST /token/data` `{ tokenIds }` | None (relies on unauthenticated route!) | **Active** (`get-nfts/index.js:302`) |
| `auth.js` | `handleLogin` | `POST /auth` | None | Dormant (`LoginForm` rendered only if `this.state.isAuth === false`, which is never set) |
| `auth.js` | `getExpirationDate` | `GET /auth/expiration` | `Bearer` | Exported, unused |
| `users.js` | `createUser` | `POST /users` (`ignoreEmailCheck: true`) | None | Dormant (`LoginForm`) |
| `users.js` | `resetPassword` | `GET /users/resetpassword/:email` | None | Exported, unused |
| `users.js` | `updateUser` | `PUT /users/:id` | `Bearer` | Exported, unused |

---

## 5. Known Quirks & Pitfalls

1. **Module-Scoped Mutable Globals (`App.js:31-32`, `get-nfts/index.js:26`):** `userIdParam`, `publicIdParam`, and `targetData` are stored in module-level `let` variables outside React state. Switching between two sharable collection URLs in the same browser session without a full reload can serve stale `targetData` / `tokensCache`.
2. **Hard Dependency on Public `POST /token/data`:** Just like `tokentiger-embed-app`, `src/services/token-tiger/token.js` sends no `Authorization` header.
3. **Unused Legacy PSF Code:** `SlpMutableData` (instantiated in `get-nfts/index.js:76`), `TokenCard`, `components/footer/get-cid.js` (BCH memo CID lookup), `components/servers/select-server-view.js`, and `components/balance.js` are inherited from the PSF `nft-collection` boilerplate and largely bypassed in favor of `pearson-api` + `SharedTokenCard`.
4. **Unsanitized Markdown HTML (`MarkdownFormat.js`):** Injects `marked.parse()` output via `dangerouslySetInnerHTML` without HTML sanitization.
