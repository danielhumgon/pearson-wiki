---
title: "Client: tokentiger-embed-app"
scope: "clients"
repos: ["tokentiger-embed-app", "pearson-api"]
source_files:
  - "tokentiger-embed-app/package.json"
  - "tokentiger-embed-app/config.json"
  - "tokentiger-embed-app/src/App.js"
  - "tokentiger-embed-app/src/index.js"
  - "tokentiger-embed-app/src/services/tokenTiger.js"
  - "tokentiger-embed-app/src/hooks/state.js"
  - "tokentiger-embed-app/src/pages/HomePage/HomePage.js"
  - "tokentiger-embed-app/src/pages/CollectionPage/CollectionPage.js"
  - "tokentiger-embed-app/src/pages/CollectionPage/About.js"
  - "tokentiger-embed-app/src/pages/TokenInfo/TokenInfo.js"
  - "tokentiger-embed-app/src/components/TokenCard/TokenCard.js"
  - "tokentiger-embed-app/src/components/ExploreSection/ExploreSection.js"
  - "tokentiger-embed-app/src/components/ExploreSection/ExploreCard.js"
  - "tokentiger-embed-app/src/components/MarkdownFormat/MarkdownFormat.js"
  - "tokentiger-embed-app/src/ThemeProvider.js"
  - "tokentiger-embed-app/src/theme.js"
  - "tokentiger-embed-app/src/theme/tokens.js"
tags: ["client", "react", "embed", "sharable-collection", "ipfs", "pearson-api"]
last_verified: "2026-12-16"
---

# Client: `tokentiger-embed-app`

`tokentiger-embed-app` (package name `embed-sharable-app`) is a lightweight, read-only **React 19 + React Router 7 + Bootstrap 5** web application designed to showcase one or more Token Tiger **Sharable NFT Collections** as a standalone or embeddable storefront/gallery. It requires **zero user authentication** — all data comes from public `pearson-api` endpoints and an IPFS gateway.

---

## 1. Tech Stack & Configuration

| Aspect | Details |
|---|---|
| Runtime / UI | React `19.2.4`, `react-router-dom` `7.13.0`, `react-bootstrap` `2.10.10`, `bootstrap` `5.3.8`, `lucide-react`, `marked` `17.0.1` |
| Build Tool | Create React App (`react-scripts` 5.0.1) + `shx` |
| `config.json` Pattern | Root `config.json` holds `{ "urls": [ "<sharable-url>", ... ] }`. Running `npm start` executes `npm run copy-config` (`shx cp config.json src/config.json`) before starting the dev server so `src/hooks/state.js` can statically import `../config.json`. (**Gotcha:** `npm run build` does **not** run `copy-config` automatically — operators must run `npm run copy-config` manually before building!) |
| Theming | `ThemeProvider` (`src/ThemeProvider.js`) maps `src/theme/tokens.js` (`#070A0F` dark canvas, `#42be8f` brand green) onto `--tt-*`, `--theme-*`, and `--bs-*` CSS custom properties. |

### Environment Variables

| Env Var | Used In | Purpose |
|---|---|---|
| `REACT_APP_API_URL` | `src/services/tokenTiger.js:2` | Base URL of `pearson-api` (no trailing slash) |
| `REACT_APP_IPFS_GATEWAY` | `src/services/tokenTiger.js:3`, `TokenCard.js:7` | IPFS file gateway host (used as `${GATEWAY}/ipfs/view/<cid>/data.json` and `${GATEWAY}/ipfs/download/<payloadCid>`) |
| `REACT_APP_FRONT_URL` | `src/pages/TokenInfo/TokenInfo.js:7` | Main `token-tiger-v1` web app base URL; "Buy NFT" opens `${FRONT_URL}/buy/${selectedToken.tokenId}` in a new tab |

### `config.json` URL Parsing Contract (`src/hooks/state.js:19-24`)
Each URL in `config.json`'s `urls` array is parsed positionally via `sharable.split('/')`:
- Format expected: `https://<host>/users/share/nft/<userId>/<publicId>` (index `6` = `userId`, index `7` = `publicId`).
- Note: The scheme + host in `config.json` is ignored when fetching; only `userId` and `publicId` are extracted and sent to `REACT_APP_API_URL`.

---

## 2. Routes & State Architecture

App state is managed by a single custom hook `useAppState()` (`src/hooks/state.js`) instantiated in `src/App.js` and passed via the `appData` prop:
- `data`: Array of `{ userId, publicId, sharableData, tokens }` loaded once (`dataAlreadyLoaded` flag).
- `selectedCollection`: Active collection object.
- `selectedToken`: Active hydrated token object (in-memory only).
- `tokensData`: In-memory cache map `{ [tokenId]: hydratedTokenData }`.

| Route | Component | Behavior |
|---|---|---|
| `/` | `HomePage` (`src/pages/HomePage/HomePage.js`) | Loads all configured collections via `getSharablesData()` and renders `ExploreSection` → grid of `ExploreCard` tiles showing `collectionLabel`, `subtitle`, `portraitUrl` (or `default.png`), and token count badge. |
| `/collection/:publicId` | `CollectionPage` (`src/pages/CollectionPage/CollectionPage.js`) | Finds matching collection by `publicId`, renders expandable `About` panel (Markdown rendered via `marked` with `target="_blank"` links), and displays a responsive grid of `TokenCard` items. |
| `/token/:tokenId` | `TokenInfo` (`src/pages/TokenInfo/TokenInfo.js`) | Displays `selectedToken` media carousel (from `mutableData.userData.media`, falling back to `tokenIcon`), title, conditional **"Buy NFT"** button (when `marketData && onSale` are truthy → opens `${REACT_APP_FRONT_URL}/buy/${tokenId}`), and Markdown body (`MarkdownFormat`). |

> **Deep-Link Limitation:** `TokenInfo` reads `selectedToken` and `selectedCollection` exclusively from React state (`appData`), ignoring the `:tokenId` URL parameter! Navigating directly to `/token/:tokenId` (or refreshing the page) renders `"Token not found"` and clicking `"Back to Collection"` throws a TypeError if `selectedCollection` is `null` (`TokenInfo.js:41`).

---

## 3. `pearson-api` & IPFS Gateway Dependencies

Service layer: `tokentiger-embed-app/src/services/tokenTiger.js`.

| Function | HTTP Call | Auth | Used By | Purpose |
|---|---|---|---|---|
| `getSharableCollectionData({ userId, publicId })` | `GET ${REACT_APP_API_URL}/users/share/nft/${userId}/${publicId}` | Public | `hooks/state.js` | Fetches collection metadata (`collectionLabel`, `subtitle`, `about`, `portraitUrl`) and `tokens[]` (`{ tokenId, ... }`). |
| `getSharableTokens({ publicId })` | `GET ${REACT_APP_API_URL}/users/share/nft/tokens/${publicId}` | Public | _(Exported, currently unused)_ | Alternate token list lookup by `publicId`. |
| `getTokenData(tokenIds)` | `POST ${REACT_APP_API_URL}/token/data` `{ tokenIds }` | Public (relies on `ensureUser` being commented out in `pearson-api`!) | `TokenCard.js` | Fetches SLP genesis data, `mutableData` URL, `marketData`, and `onSale` flag one token at a time (`[tokenId]`). |
| `getDataFromIpfsGateway(url)` | `GET ${REACT_APP_IPFS_GATEWAY}/ipfs/view/${url}` | Public | `TokenCard.js` | Fetches `${mutableDataCid}/data.json` containing `tokenIcon`, `about`, `fullSizedUrl`, `payloadCid`, and JSON-stringified `userData` (`markdown`, `media[]`). |
| Direct download | `window.open(${REACT_APP_IPFS_GATEWAY}/ipfs/download/${payloadCid})` | Public | `TokenCard.js:36` | Enabled only when `mutableData.payloadCid` is present (public/unencrypted tokens). |

### Key Architectural Notes & Caveats
1. **Hard Dependency on Unauthenticated `POST /token/data`:** `tokentiger-embed-app` has no login flow and sends no `Authorization` header. If `ensureUser` is ever re-enabled on `POST /token/data` in `pearson-api`, this app (and `tokentiger-collector-spa`) will break unless a public token-read endpoint is introduced.
2. **N+1 Token Fetches:** Each `TokenCard` independently calls `POST /token/data` with `[tokenId]` and then fetches `${mutableCid}/data.json` from the IPFS gateway, caching results in `appData.tokensData` (note: concurrent cards call `setTokensData({ ...appData.tokensData, [tokenId]: data })` with a stale closure snapshot rather than functional updater `prev => ({ ...prev, [tokenId]: data })`).
3. **Raw HTML / XSS Surface:** `About.js` and `MarkdownFormat.js` pass `marked.parse(...)` directly into `dangerouslySetInnerHTML` without DOMPurify sanitization.
4. **StrictMode Disabled:** `src/index.js` explicitly omits `<React.StrictMode>` to prevent double effect invocation.
