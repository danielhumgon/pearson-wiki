---
title: "Client: token-tiger-v1"
scope: "clients"
repos: ["token-tiger-v1", "pearson-api", "payment-api"]
source_files:
  - "token-tiger-v1/package.json"
  - "token-tiger-v1/craco.config.js"
  - "token-tiger-v1/src/index.js"
  - "token-tiger-v1/src/App.js"
  - "token-tiger-v1/src/i18n.js"
  - "token-tiger-v1/src/redux/configureStore.js"
  - "token-tiger-v1/src/redux/actions.js"
  - "token-tiger-v1/src/redux/reducers/index.js"
  - "token-tiger-v1/src/redux/reducers/collections.js"
  - "token-tiger-v1/src/redux/reducers/create-form.js"
  - "token-tiger-v1/src/redux/reducers/credits.js"
  - "token-tiger-v1/src/redux/reducers/dashboard.js"
  - "token-tiger-v1/src/redux/reducers/gallery.js"
  - "token-tiger-v1/src/services/auth.js"
  - "token-tiger-v1/src/services/user.js"
  - "token-tiger-v1/src/services/project.js"
  - "token-tiger-v1/src/services/payload.js"
  - "token-tiger-v1/src/services/token.js"
  - "token-tiger-v1/src/services/gallery.js"
  - "token-tiger-v1/src/services/ipfs.js"
  - "token-tiger-v1/src/services/openai.js"
  - "token-tiger-v1/src/services/payment.js"
  - "token-tiger-v1/src/pages/create.js"
  - "token-tiger-v1/src/pages/collections.js"
  - "token-tiger-v1/src/pages/dashboard.js"
  - "token-tiger-v1/src/pages/gallery.js"
  - "token-tiger-v1/src/pages/payment.js"
  - "token-tiger-v1/src/pages/buy.js"
  - "token-tiger-v1/src/pages/editor.js"
  - "token-tiger-v1/src/pages/viewer.js"
  - "token-tiger-v1/src/pages/downloads.js"
  - "token-tiger-v1/src/pages/contact.js"
  - "token-tiger-v1/src/pages/terms.js"
  - "token-tiger-v1/src/pages/studio.js"
  - "token-tiger-v1/src/components/uppy-handler.js"
  - "token-tiger-v1/src/components/batch-create.js"
  - "token-tiger-v1/src/components/batch-dashboard.js"
  - "token-tiger-v1/src/components/buyCreditsModal.js"
  - "token-tiger-v1/src/components/stripePaymentForm.js"
  - "token-tiger-v1/src/components/buyTokenModal.js"
  - "token-tiger-v1/src/components/clickwrap.js"
  - "token-tiger-v1/src/components/loginForm.js"
  - "token-tiger-v1/src/components/creditsModal.js"
  - "token-tiger-v1/src/components/download.js"
  - "token-tiger-v1/src/components/burn.js"
  - "token-tiger-v1/src/components/markdownEditor.js"
  - "token-tiger-v1/src/components/pdf-viewer.js"
tags: ["client", "react", "redux", "uppy", "tus", "stripe", "pearson-api", "payment-api", "i18n"]
last_verified: "2026-12-16"
---

# Client: `token-tiger-v1`

`token-tiger-v1` is the flagship **React 18 + Redux Toolkit** web application for Token Tiger. It is the **only** client that integrates with both [`pearson-api`](../pearson-api/overview.md) and [`payment-api`](../payment-api/overview-and-architecture.md) (Stripe + BCH credit purchases), and supports the widest surface of features: single & bulk NFT creation, fungible & Type-65 minting (in Pro Mode), collections & drag-and-drop sorting, sharable collections, mutable data editing (Simple / Templates / Monaco JSON), secondary-market buy/sell, burn-to-redeem downloads, PDF/Markdown payload viewing, and public gallery browsing.

---

## 1. Tech Stack, Build & Internationalization

| Aspect | Implementation |
|---|---|
| Core | React `18.2.0`, `react-router-dom` `6.4.2`, `@reduxjs/toolkit` `1.9.0`, `axios` `1.1.3` |
| Build | CRA (`react-scripts` 5.0.1) wrapped with `@craco/craco` (`craco.config.js` polyfills Node `Buffer`) |
| Uploads | `@uppy/core` 3.0.4, `@uppy/tus` 3.0.5, `@uppy/react` 3.0.2 (custom `UppyDashboard` + hidden `@uppy/react` `Dashboard`) |
| Payments | `@stripe/stripe-js` 9.7.0, `@stripe/react-stripe-js` 6.4.0 (`CardElement`), `react-qr-code`, `react-countdown` |
| Editors & Viewers | `@monaco-editor/react` 4.7.0 (JSON mutable data), `overtype` 1.2.3 (Markdown editor), `markdown-to-jsx` (viewer), `react-pdf` 5.7.2 + `pdfjs-dist` 2.12.313 |
| Drag & Drop | `@dnd-kit/core`, `@dnd-kit/sortable` (persisted token ordering) |
| UI / Forms | `formik`, `@radix-ui/themes`, `reactjs-popup`, `framer-motion`, `react-toastify`, `react-simple-captcha` |
| i18n | `i18next` + `react-i18next` + `i18next-browser-languagedetector` (`src/i18n.js`). Locales: `en` (`src/locales/en.json`) & `es` (`src/locales/es.json`), persisted in `localStorage['i18nextLng']`. |

### Environment Variables

| Env Var | Where Used | Purpose |
|---|---|---|
| `REACT_APP_API_URL` | `src/services/{auth,user,project,payload,token,gallery,ipfs,openai}.js`, `components/uppy-handler.js` | Base URL of `pearson-api` |
| `REACT_APP_PAYMENT_URL` | `src/services/payment.js` | Base URL of `payment-api` |
| `REACT_APP_IPFS_GATEWAY` | `src/services/token.js` | IPFS gateway base URL for `/ipfs/view/<cid>` (note: `download.js:151` and `editor.js:751,813` hardcode `https://files.tokentiger.com`) |
| `REACT_APP_STRIPE_PUBLISHABLE_KEY` | `src/components/stripePaymentForm.js` | Stripe publishable key (`pk_...`) for `loadStripe()` |
| `REACT_APP_PUBLIC_GALLERY` | `src/pages/gallery.js` | MongoDB `galleryId` displayed on `/gallery` |
| `REACT_APP_INBOX_GALLERY` | `src/services/gallery.js` | MongoDB `galleryId` probed once per session (`loadInboxGallery`); enables the "Feature in Public Gallery" toggle when valid |
| `REACT_APP_SPA_URL` | `src/components/{sharableLink,publicCollectionCard}.js` | Base URL of `tokentiger-collector-spa` (`share.tokentiger.com`) for generating sharable collection links |
| `REACT_APP_TOKEN_EXPLORER` | `src/components/{tokensCard,batch-dashboard,burn,export,downloadsTable,created-*,replicateWarning,sharableModal}.js` | Block/token explorer base URL for txid/tokenId links |
| `REACT_APP_MAINTENANCE` | `src/App.js` | When `'true'`, replaces entire app with `<Maintenance />` |

---

## 2. Routing, Auth Guard & Local Storage (`src/App.js`, `src/services/auth.js`)

### LocalStorage Keys
- `TokenTigerUser`: `{ _id, username, jwt, projects, email, emailVerified, chatId, credit, tosVersion, addresses }`
- `TokenTigerUser-payment`: `{ _id, jwt }` (`payment-api` session)
- `TokenTigerUser-mode`: `'Dark'` \| `'Light'`
- `TokenTigerUser-proMode`: `'true'` \| `'false'` (unlocks Fungible & Type-65 tabs, `collections65` section, `maxCopies`, `allowResale`)

### Startup Verification (`src/App.js:65-99`)
- On boot, if `isLoggedIn()` (`!!getUser().email`), calls `GET /auth/expiration` (`verifyTokenExpiration()`). If remaining hours `< 1`, logs out and clears Redux state. Otherwise calls `refreshUserData()` (`GET /users/:id`) and redirects to `/gallery` unless pathname matches `allowRoutes` (`['/terms', '/view', '/editor/', '/buy', 'contact', 'payment']`).
- Also calls `loadInboxGallery()` (`GET /gallery/${REACT_APP_INBOX_GALLERY}`) to set `state.galleries.inboxAvailable`.

### Routes (`src/App.js:132-148`)

| Path | Page Component | Purpose |
|---|---|---|
| `/login` | `Login` (`pages/login.js` + `components/loginForm.js`) | Login, Sign Up (`ignoreEmailCheck: true`), Password Reset. On login/signup, also authenticates against `payment-api` (`POST /auth` with `{ email, password: user._id }`), fetches wallet addresses (`GET /users/addr/:id`), and checks ToS version (`GET /tos/version` → triggers `ClickWrap` modal if behind). |
| `/gallery` | `Gallery` (`pages/gallery.js`) | Infinite-scroll (10 per page) view of `REACT_APP_PUBLIC_GALLERY` (`GET /gallery/:id`, `GET /users`, `POST /token/data/`, `GET /token/icon/:id`). Default landing route. |
| `/create` | `Create` (`pages/create.js`) | Mode toggle between **Single** (`CreateNFT`, or in Pro Mode also `CreateFungible` and `CreateType65NFT`) and **Batch** (`BatchCreate`). |
| `/dashboard` | `Dashboard` (`pages/dashboard.js` → `BatchDashboard`) | Live-polling (every 8s) bulk batch & job status monitor with status/collection filters and "Add Token" append flow. |
| `/collections` | `Collections` (`pages/collections.js`) | Unified explorer for 5 sections: Type-1 Projects (`collections`), Type-65 Projects (`collections65`, Pro Mode), Sharable Collections (`sharable`), User Wallet (`user-wallet`), and Public Collections (`publicCollections`). Supports `@dnd-kit` drag-and-drop sorting persisted via `POST /token/sort`. |
| `/payment` | `Payment` (`pages/payment.js` + `BuyCreditsModal`) | Credit plans: Basic ($2.99 / 3 credits, `type: 1`), Advanced ($4.99 / 10 credits, `type: 2`), Enterprise (`/contact`). Opens `BuyCreditsModal` (Stripe CardElement or BCH QR/countdown). |
| `/buy/:id` | `Buy` (`pages/buy.js` + `BuyTokenModal`) | Secondary-market purchase page linked from `tokentiger-collector-spa` and `tokentiger-embed-app`. Shows listing price + 1-credit platform fee and executes `POST /macro/buy/`. |
| `/editor/:id/:collectionId` | `MonacoWithIcon` (`pages/editor.js`) | 4-tab mutable data editor: **Simple** (icon upload, NSFW, about, userData JSON), **Replicate** (`POST /macro/replicate/`), **Templates** (`OverType` Markdown + IPFS image upload via `POST /ipfs/psffpp` for Blog Post & Multimedia Blog), and **Advanced** (Monaco JSON editor with read-only field protection for `payloadId`, `mediaType`, `payloadCid`, `createdAt`, `marketData`). |
| `/view/:id` | `Viewer` (`pages/viewer.js`) | Fetches `GET /metadatas/bytoken/:tokenId` + `GET /metadatas/showFiles/:metadataId` blob. Renders PDFs via `PDFViewer` (`react-pdf`), Markdown via sanitized `markdown-to-jsx`, auto-downloads `.zip`, or displays images inline. |
| `/downloads` | `Download` (`pages/downloads.js` + `DownloadsTable`) | Lists `user.downloads` from `refreshUserData()` and re-downloads decrypted payloads via `GET /metadatas/download/:metadataId`. |
| `/contact` | `Contact` (`pages/contact.js`) | Support form protected by client-side `react-simple-captcha` → `POST /contact/us`. |
| `/faq` | `Faq` (`pages/faq.js`) | Static FAQ accordion. |
| `/terms` | `Terms` (`pages/terms.js`) | Static placeholder page (actual ToS acceptance uses `ClickWrap` modal via `/tos/content`). |
| _(`/studio` commented out)_ | `Studio` (`pages/studio.js`) | Disabled route for OpenAI DALL-E image generation (`POST /openai/generate`, `POST /openai/download`). |

---

## 3. Redux Store (`src/redux/`)

Configured via `@reduxjs/toolkit` `configureStore` (`src/redux/configureStore.js`) with 5 slices, re-exported together with `useSelector`/`useDispatch` from `src/redux/actions.js`:

| Slice (`state.<key>`) | File | Key State |
|---|---|---|
| `collections` | `reducers/collections.js` | `value` (projects), `alreadyLoaded`, `selected` (type 1), `selected65`, `tokensByCollections` (`{ [collectionId \| publicId \| 'user-wallet-tokens']: Token[] }`), `sharables`, `shareablesAlreadyLoaded`, `selectedSharable`, `userWalletNeedLoad`, `selectedCollectionsSection`, `proMode`, `editorCache` |
| `createForm` | `reducers/create-form.js` | Persists draft form state + file refs across unmounts for `value` (NFT), `type65value`, `fungibleValues`, `uppyStarted`, `username` |
| `galleries` | `reducers/gallery.js` | `galleries` (`{ [galleryId]: { [tokenId]: { tokenIcon, tokenName, ownerUsername } } }`), `inboxAvailable` |
| `credit` | `reducers/credits.js` | `value` (`{ available, ... }`) |
| `dashboard` | `reducers/dashboard.js` | `batches`, `items`, `icons` (`{ [txid]: iconUrl }`), `droppedIds`, `selectedId`, `statusFilter`, `collectionFilter` |

---

## 4. Key Client Workflows

### 4.1 Uppy + TUS Upload & Thumbnail Generation (`src/components/uppy-handler.js`)
- Uses a **single module-level `Uppy` instance** configured with `@uppy/tus` pointing to `${REACT_APP_API_URL}/files` (no `Authorization` header).
- Allowed types: `image/*`, `.pdf`, `.zip`, `.md`, `.markdown`, `text/markdown`, `video/*`, `audio/*`. Custom `onBeforeFileAdded` rejects `image/gif` > 1 MB.
- `file-added` auto-generates a second file with `meta: { isThumbnail: true }`:
  - Images: 512×512 via `Dashboard:ThumbnailGenerator`
  - GIFs: clones original blob as `thumbnail-<name>`
  - Video: seeks to `t = 3s`, captures `<canvas>` JPEG
  - PDF / ZIP / Markdown / Audio: attaches bundled SVG placeholder (`PDFSVG`, `ZIPSVG`, `MDSVG`, `AUDIOSVG`)
- Note: `onBeforeUpload` sets `meta: { fileNameToEncrypt, resize: 1500 }`.

### 4.2 Token Creation Flows
- **Single Type-1 NFT (`components/create-nft.js:847-955`):** Now routes through the **bulk tokenization pipeline**! Generates unique collision-safe filenames (`${Date.now()}-${seq}-${storedName}`), uploads original + thumbnail via TUS, sleeps 1s (for server TUS rename), calls `POST /macro/payload/bulk` with a 1-item array, refreshes credits, and navigates to `/dashboard`.
- **Batch NFT (`components/batch-create.js`):** Accepts up to `10` files (`MAX_BATCH_ITEMS`), uploads each file + auto-thumbnail serially through `UppyHandler`, then calls `POST /macro/payload/bulk` (new batch) or `POST /macro/payload/bulk/:batchId/items` (append mode). `BatchDashboard` polls `GET /macro/payload/bulk/user/:userId` and `GET /macro/payload/bulk/:batchId` every **8 seconds**.
- **Fungible SLP (`components/create-fungible.js`) & Type-65 NFT (`components/create-type65-nft.js`):** Still use the synchronous pipeline: TUS upload → `POST /macro/metadata/` (thumbnail, `ignoreEncryption: true`) → `POST /macro/metadata/` (main, `ignoreEncryption: true`, linking `meta.filePreview`) → `POST /token/tokenize-payload/` (fungible sends to user's own `cashAddress` from `GET /users/addr/:id`; Type-65 sends to project + optionally calls `POST /gallery/nft/add`).

### 4.3 Credits & Dual-Rail Payments (`components/buyCreditsModal.js`, `stripePaymentForm.js`, `services/payment.js`)
1. On login/signup, `LoginForm` calls `POST ${PAYMENT_URL}/auth` using `{ email: user.email, password: user._id }`, storing `{ _id, jwt }` in `TokenTigerUser-payment`.
2. Opening `BuyCreditsModal` checks `GET /payments/` for an existing `'in-process'` payment for `paymentUser._id` (auto-cancelling via `PUT /payments/cancel/:id` if older than 10 minutes).
3. **Stripe Embedded Card rail:**
   - Calls `POST /payments` with `{ payment: { userId: paymentUser._id, type, paymentMethod: 'Stripe', stripeUiMode: 'embedded' } }` → receives `{ payment, clientSecret }`.
   - `StripePaymentForm` mounts Stripe `<Elements>` + `<CardElement>`, runs `stripe.confirmCardPayment(clientSecret, { payment_method: { card } })`, then calls `POST /payments/stripe/verify/:paymentId` to trigger `pearson-api` credit top-up.
   - Cancel calls `PUT /payments/cancel/:id`.
4. **BCH rail:**
   - Calls `POST /payments` (`paymentMethod` omitted → defaults `'Blockchain'`) → receives `priceSats`, `priceUSD`, `creditsQuantity`.
   - Polls `GET /users/address/:pearsonId` every **5 seconds**. Displays QR code (toggleable between bare CashAddr and `bitcoincash:...?amount=<bch>`) with a 10-minute countdown.
   - Detects mempool receipt when `lastPaymentTime > lastReviewTime`, and triggers `onSuccess()` (re-fetching `pearson-api` credits) once `lastPaymentTime <= lastReviewTime` (sweep & credit complete).
   - Cancel calls `DELETE /payments/:id`; countdown timeout calls `PUT /payments/cancel/:id`.

### 4.4 Redeem / Burn Flows (`components/download.js`, `components/burn.js`)
- **Redeem (`download.js`):** Fetches `mutableData.payloadId` from `https://files.tokentiger.com/ipfs/view/<mutableDataCid>/data.json`, downloads via `GET /metadatas/download/:metadataId`, then burns the token (`POST /token/burn/project`, `POST /token/burn/user`, or for sharables, `POST /token/export/sharable` to hardcoded burn address `simpleledger:qqsrke9lh257tqen99dkyy2emh4uty0vkyflye6lwa`) and navigates to `/downloads`.

---

## 5. Services Layer Summary (`src/services/`)

All API calls are centralized in 9 service modules (see [Endpoint Usage Matrix](./endpoint-usage-matrix.md) for the complete cross-client mapping):
- `auth.js`: `/auth`, `/auth/expiration`, `/users/:id`
- `user.js`: `/users`, `/users/resetpassword/:email`, `/users/:id`, `/token/user-tokens`, `/users/addr/:id`, `/token/export/user`, `/users`, `/users/email/verification` (GET & POST), `/users/credit/load`, `/contact/us`, `/tos/version`, `/tos/content`
- `project.js`: `/projects/` (GET/POST), `/projects/:id` (GET/PUT), `/projects/public`, `/users/share/nft/create`, `/users/share/nft/collections/`, `/users/share/nft/tokens/:publicId`, `/users/share/nft/update`, `/token/export/sharable`
- `payload.js`: `/macro/metadata/`, `/metadatas/byproject/:id`, `/metadatas/download/:id`, `/metadatas/showFiles/:id`, `/metadatas/bytoken/:id`, `/macro/payload/bulk`, `/macro/payload/bulk/:batchId/items`, `/macro/payload/bulk/:batchId`, `/macro/payload/bulk/user/:userId`
- `token.js`: `/token/tokenize-payload/`, `/token/project-tokens`, `/token/icon/:id`, `/token/data/`, `/token/export/project`, `/token/burn/project`, `/token/burn/user`, `/token/info/:id`, `/token/update/mutable`, `/macro/replicate/`, `/token/sell/`, `/macro/buy/`, `/token/sell/cancel`, `/token/sort`, `/token/sort/order`
- `gallery.js`: `/gallery/nft/add`, `/gallery/:id`
- `ipfs.js`: `/ipfs/psffpp`
- `openai.js`: `/openai/generate`, `/openai/download` _(dormant — `/studio` route disabled)_
- `payment.js` (`REACT_APP_PAYMENT_URL`): `/users/address/:id`, `/auth`, `/payments` (POST/GET), `/payments/cancel/:id`, `/payments/:id` (DELETE), `/payments/stripe/verify/:id`

---

## 6. Observed Bugs & Quirks

1. **Leftover `debugger;` statement:** `src/pages/collections.js:422` contains a live `debugger;` inside `getTokens()`.
2. **Wrong array spliced in `editSharable`:** `src/redux/reducers/collections.js:149` executes `state.value.splice(indextoReplace, 1)` instead of `state.sharables.splice(...)` when hiding a sharable collection.
3. **Unauthenticated `/buy/:id` fails on seller lookup:** `/buy` is allowed for logged-out users (`App.js:50`), but `pages/buy.js:69` calls `fetchUserData(marketData.sellerId)` (`GET /users/:id`), which requires a Bearer JWT on `pearson-api` → 401 causes the page to render `"No Longer For Sale"`.
4. **Hardcoded IPFS Gateway URLs:** `components/download.js:151` and `pages/editor.js:751,813` hardcode `https://files.tokentiger.com/ipfs/view/...` instead of using `REACT_APP_IPFS_GATEWAY`.
5. **Client-Side Only Captcha:** `pages/contact.js` validates `react-simple-captcha` purely in browser JavaScript; `pearson-api` `POST /contact/us` performs no server-side captcha verification.
6. **Placeholder `/terms` Page:** `pages/terms.js` still renders Lorem Ipsum; live Terms of Service come from `GET /tos/content` inside `components/clickwrap.js`.
