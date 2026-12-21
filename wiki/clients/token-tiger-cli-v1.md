---
title: "Client: token-tiger-cli-v1"
scope: "clients"
repos: ["token-tiger-cli-v1", "pearson-api"]
source_files:
  - "token-tiger-cli-v1/package.json"
  - "token-tiger-cli-v1/token-tiger-cli.js"
  - "token-tiger-cli-v1/config/index.js"
  - "token-tiger-cli-v1/.env.example"
  - "token-tiger-cli-v1/src/lib/app-utils.js"
  - "token-tiger-cli-v1/src/lib/bulk-manifest.js"
  - "token-tiger-cli-v1/src/lib/cli-util.js"
  - "token-tiger-cli-v1/src/lib/collection-id.js"
  - "token-tiger-cli-v1/src/lib/credit-utils.js"
  - "token-tiger-cli-v1/src/lib/errors.js"
  - "token-tiger-cli-v1/src/lib/output.js"
  - "token-tiger-cli-v1/src/lib/paths.js"
  - "token-tiger-cli-v1/src/lib/thumbnail-resolver.js"
  - "token-tiger-cli-v1/src/lib/token-policy.js"
  - "token-tiger-cli-v1/src/lib/tus-upload.js"
  - "token-tiger-cli-v1/src/commands/info.js"
  - "token-tiger-cli-v1/src/commands/login.js"
  - "token-tiger-cli-v1/src/commands/create-user.js"
  - "token-tiger-cli-v1/src/commands/check-balance.js"
  - "token-tiger-cli-v1/src/commands/create-collection.js"
  - "token-tiger-cli-v1/src/commands/create-sharable-collection.js"
  - "token-tiger-cli-v1/src/commands/show-collections.js"
  - "token-tiger-cli-v1/src/commands/show-collection-tokens.js"
  - "token-tiger-cli-v1/src/commands/export-token.js"
  - "token-tiger-cli-v1/src/commands/create-token.js"
  - "token-tiger-cli-v1/src/commands/create-bulk-tokens.js"
  - "token-tiger-cli-v1/src/commands/append-bulk-tokens.js"
  - "token-tiger-cli-v1/src/commands/show-bulk-batch.js"
  - "token-tiger-cli-v1/src/commands/show-bulk-jobs.js"
  - "token-tiger-cli-v1/skills/token-tiger-cli/SKILL.md"
tags: ["client", "cli", "commander", "tus", "sharp", "bulk-tokenization", "pearson-api", "skills"]
last_verified: "2026-12-17"
---

# Client: `token-tiger-cli-v1`

`token-tiger-cli-v1` is an ESM Node.js (v20+) command-line client built with **Commander 12**, **Axios**, **tus-js-client**, **sharp**, and **cli-table** that talks directly to [`pearson-api`](../pearson-api/overview.md). It covers authentication, credit checks (available + reserved), collection management, single and bulk NFT minting with automatic thumbnails and token policies, and token export. It does **not** talk to `payment-api`.

---

## 1. Architecture, Config & Local Session

- **Entrypoint:** `token-tiger-cli-v1/token-tiger-cli.js` registers a global `--json` flag and 14 subcommands (`program.name('token-tiger')`) via `bindAction()`, then calls `program.parseAsync(process.argv)`.
- **Command Pattern:** One class per file in `src/commands/` exposing `run(flags)` and `validateFlags(flags)` with instance-property dependency injection for Mocha/Sinon unit tests (346 unit tests at 100% coverage + 4 integration tests).
- **Exit Codes & `--json` Contract:** Every command returns `1` on success and `0` on failure; `bindAction()` sets `process.exitCode = 1` on any falsy return or thrown error (including Commander parse errors when `--json` is passed). In `--json` mode, commands emit exactly one JSON object to stdout (`{ ok: true, command, data }` or `{ ok: false, command, error: { code, message, status, details } }`) and suppress human logs/tables.
- **Structured Error Codes (`src/lib/errors.js`):** `ERR_VALIDATION`, `ERR_POLICY_CONFLICT`, `ERR_AUTH`, `ERR_INSUFFICIENT_CREDITS`, `ERR_FILE_NOT_FOUND`, `ERR_THUMBNAIL`, `ERR_TIMEOUT`, `ERR_API`, `ERR_NETWORK`, `ERR_UNKNOWN`.
- **Output Redaction (`src/lib/output.js`):** Recursively strips `mnemonic`, `wif`, `password`, and `emailVerificationCode` from serialized JSON payloads and allowlists command response fields.

### Environment Variables (`config/index.js` via `dotenv/config`)

| Env Var | Config Key | Default | Used Today? |
|---|---|---|---|
| `TOKEN_TIGER_API_BASE_URL` | `apiBaseUrl` | `'http://localhost:5001'` | Yes — base URL for all HTTP & TUS calls |
| `TOKEN_TIGER_INBOX_GALLERY` | `inboxGalleryId` | `''` | Yes — optional `POST /gallery/nft/add` in `create-token` (documented in `.env.example`; bulk commands resolve inbox gallery server-side) |
| `TOKEN_TIGER_DEFAULT_THUMBNAIL` | `defaultThumbnail` | `''` | Yes — fallback thumbnail image path for non-image assets when `-t` / `--default-thumbnail` / `manifest.defaultThumbnail` are not set |
| `TOKEN_TIGER_EXPLORER_URL` | `explorerUrl` | `'https://token.fullstack.cash/?tokenid='` | Defined in config & `.env.example` for SLP explorer link formatting |
| `TOKEN_TIGER_TOKEN` | `defaultToken` | `''` | Defined in config; **not consumed** by any command |
| `TOKEN_TIGER_LOG_LEVEL` | `logLevel` | `'info'` | Defined in config; **not consumed** by any command |

### Local Session File (`src/lib/paths.js`, `src/lib/app-utils.js`)
- Path: `<repoRoot>/user-data/user.json` (**contains live JWT & user object — treat as secret**).
- Written by `login` and `create-user`, and updated in-place by `create-collection`, `create-sharable-collection`, and `create-token` (when auto-creating a default collection).
- Shape: `{ JWT: "<REDACTED>", projects: ["<projectId>", ...], user: { _id, email, projects, nftSharedCollections, ... } }`.

### Shared Libraries (`src/lib/`)
- `paths.js`: ESM-safe resolution of `projectRoot`, `userDataDir`, `userDataFilePath(name)`, and `assetsThumbnailsDir`.
- `app-utils.js`: `sleep(ms)`, `getSessionInfo('user.json')`, `saveUserData('user.json', data)`.
- `errors.js`: `CliError`, `ERROR_CODES`, `normalizeError(err)`, `stripSensitiveFields(value)`.
- `output.js`: `CliOutput` — unified stdout/stderr emitter for human mode vs. `--json` single-envelope output.
- `collection-id.js`: `classifyCollectionTokenId(raw)` distinguishes a **24-hex MongoDB ObjectId** (`kind: 'collection'`) from a **numeric string** (`kind: 'sharable'`, matching `nftSharedCollections[].publicId`). Used by `show-collection-tokens` and `export-token`.
- `tus-upload.js`: `TusUploader` (5 MiB chunks, retries `[0, 3000, 5000, 10000]`, streams `fs.createReadStream` with `Authorization: Bearer <jwt>`, configurable `postUploadDelayMs`, `quiet`/`onLog`) + `buildSafeUploadName(filePath)` (`${timestamp}-${randHex}-${sanitizedBasename}` replacing whitespace/unsafe chars so filenames with spaces upload reliably across single and bulk minting).
- `thumbnail-resolver.js`: `ThumbnailResolver` resolves thumbnails in priority order: (1) explicit `-t` / `item.thumbnail`, (2) `sharp` 512×512 PNG generated in `os.tmpdir()/token-tiger-thumbs-*` for image inputs (`.png`, `.jpg`, `.jpeg`, `.webp`, `.gif`, `.avif`, `.tiff`), (3) `--default-thumbnail` / `manifest.defaultThumbnail` / `TOKEN_TIGER_DEFAULT_THUMBNAIL`, (4) bundled PNG icons in `assets/thumbnails/{pdf,archive,video,audio,markdown,document,default}.png`. Always cleans up temp dirs via `cleanup()`.
- `token-policy.js`: `parseMaxCopies`, `resolveExplicitFlag`, `validateSingleTokenPolicy`, `validateBulkItemPolicy`, `checkAppendItemPolicies`. Enforces `ERR_POLICY_CONFLICT` when `--nsfw`/`--explicit` is combined with `--public` or `--gallery`/`addToGallery`, and blocks appending explicit items to an existing batch.
- `credit-utils.js`: `CREDIT_COST_PER_MINT` (`1`), `fetchAvailableCredits`, `fetchReservedSummary` (tallies `queued` + `processing` items from `GET /macro/payload/bulk/user/:userId`), `assertSufficientCredits`, `roundCredits`.
- `bulk-manifest.js`: Async `load(manifestPath)` supporting file paths and `-m -` stdin, validates 1–10 items (with optional `thumbnail`, `defaultThumbnail`, `maxCopies`, `allowResale`, `nsfw`/`explicit`), and builds `POST /macro/payload/bulk` (`buildCreateItems`) and `POST /macro/payload/bulk/:batchId/items` (`buildAppendItems`) request bodies.
- `cli-util.js`: Wrapper around `shelljs.echo` (boilerplate helper).

---

## 2. All 14 Commands

Invocation: `node token-tiger-cli.js [--json] <command> [flags]`

| # | Command | Source File | Flags (`*` = required) | `pearson-api` Calls | Behavior / Notes |
|---|---|---|---|---|---|
| 1 | `info` | `src/commands/info.js` | _(none)_ | _(none)_ | Prints CLI table (or JSON) of `apiBaseUrl` and session login state (`logged in as <email>` or `not logged in`). |
| 2 | `login` | `src/commands/login.js` | `-e, --email*`, `-p, --password*` | `POST /auth` | Saves `{ JWT, projects, user }` to `user-data/user.json`; outputs token & userId. |
| 3 | `create-user` | `src/commands/create-user.js` | `-e, --email*`, `-p, --password*` | `POST /users` | Body `{ user: { email, password } }`. Saves session to `user-data/user.json`; outputs token & userId. |
| 4 | `check-balance` | `src/commands/check-balance.js` | `--detailed` | `GET /users/:userId`<br>(`--detailed`: + `GET /macro/payload/bulk/user/:userId`) | Prints `availableCredits`; `--detailed` adds `reservedCredits`, `queuedItems`, `processingItems`, `effectiveTotalCredits`, and `activeBatches`. |
| 5 | `create-collection` | `src/commands/create-collection.js` | `-n, --name*`, `-t, --tokens-type <1\|65>` | `POST /projects/` | Body `{ project: { schemaVersion: 1, projectLabel, tokensType? } }`. Appends new `_id` to session. |
| 6 | `create-sharable-collection` | `src/commands/create-sharable-collection.js` | `-n, --name*`, `--public` | `POST /users/share/nft/create` | Body `{ sharableCollection: { collectionLabel, isPublic } }`. Merges returned `user` into session; outputs `publicId` and `bchAddress`. |
| 7 | `show-collections` | `src/commands/show-collections.js` | _(none)_ | `GET /projects/`, `GET /users/share/nft/collections/` | Filters `/projects/` client-side by owner/session project IDs and outputs allowlisted Collections + Sharable collections (no `wif` or wallet secrets). |
| 8 | `show-collection-tokens` | `src/commands/show-collection-tokens.js` | `-i, --id*` | 24-hex: `POST /token/project-tokens` `{ projectId }`<br>Digits: `GET /users/share/nft/tokens/:publicId` | Uses `classifyCollectionTokenId`; outputs `tokenId`, `qty`, `ticker`/`name`. |
| 9 | `export-token` | `src/commands/export-token.js` | `-c, --collection*`, `-t, --token-id*`, `-a, --address*` | 24-hex: `POST /token/export/project`<br>Digits: `POST /token/export/sharable` | Validates destination starts with `simpleledger:` or `bitcoincash:`. Outputs returned txid (`data.result`). |
| 10 | `create-token` | `src/commands/create-token.js` | `-n, --name*`, `-f, --file*`, `-t, --thumbnail`, `--default-thumbnail`, `-c, --collection`, `-u, --url`, `-d, --description`, `--nsfw`, `--explicit`, `--max-copies <n>`, `--allow-resale`, `--skip-gallery`, `-p, --public`, `-a, --address`, `--skip-balance-check` | 1. Pre-flight `GET /users/:userId` (unless `--skip-balance-check`)<br>2. `GET /projects/` (+ `POST /projects/` if none)<br>3. TUS `/files` via `TusUploader` (main + auto/explicit thumb)<br>4. `POST /macro/metadata/` (thumb, then main, `ignoreEncryption: true`)<br>5. `POST /token/tokenize-payload/` (`isNFT: true`)<br>6. Optional `POST /gallery/nft/add` | Single NFT mint. Enforces policy guardrails (`ERR_POLICY_CONFLICT`), auto-generates/resolves thumbnails when `-t` is omitted, sanitizes upload filenames, and cleans up temp thumbnails. |
| 11 | `create-bulk-tokens` | `src/commands/create-bulk-tokens.js` | `-m, --manifest*` (or `-` for stdin), `-c, --collection`, `-a, --address`, `--gallery`, `--default-thumbnail`, `--skip-balance-check`, `--dry-run` | 1. Pre-flight `GET /users/:userId` (unless `--skip-balance-check`)<br>2. `GET /projects/` (+ `POST /projects/` if none)<br>3. TUS `/files` per item (asset + auto/explicit thumb)<br>4. `POST /macro/payload/bulk` | Queues 1–10 items. `--dry-run` shows per-item auto-thumbnail labels, policies, and credit estimates (`estimatedCredits`, `availableCredits`, `remainingCredits`, `sufficientCredits`). Prints `batchId` and watch command. |
| 12 | `append-bulk-tokens` | `src/commands/append-bulk-tokens.js` | `-b, --batch*`, `-m, --manifest*` (or `-` for stdin), `--default-thumbnail`, `--skip-balance-check`, `--dry-run` | 1. `GET /macro/payload/bulk/:batchId`<br>2. Pre-flight `GET /users/:userId` (unless `--skip-balance-check`)<br>3. TUS `/files` per item<br>4. `POST /macro/payload/bulk/:batchId/items` | Enforces `existing + new <= 10` and blocks explicit/NSFW items (`ERR_POLICY_CONFLICT`) before uploading. Sends `{ originalFileName, thumbnailFileName, title }` per item (batch inherits template from oldest row). |
| 13 | `show-bulk-batch` | `src/commands/show-bulk-batch.js` | `-b, --batch*`, `--watch`, `--interval <sec=15>`, `--timeout <sec=0>` | `GET /macro/payload/bulk/:batchId` | Outputs status counts and per-item status (`title`, `status`, `payloadId`, `txid`, `error`). `--watch` polls until terminal; exceeding `--timeout` exits `1` with `ERR_TIMEOUT` and the latest batch snapshot in `error.details`. |
| 14 | `show-bulk-jobs` | `src/commands/show-bulk-jobs.js` | `--status <queued\|processing\|completed\|failed>`, `--project <id>` | `GET /macro/payload/bulk/user/:userId` | Passes `status` & `projectId` query params; outputs Batches summary and Jobs detail. |

---

## 3. Bulk Manifest Format (`src/lib/bulk-manifest.js`)

Manifests may be passed as a file path (`-m ./batch.json`) or piped via stdin (`-m -`).

```json
{
  "collection": "<optional 24-hex projectId>",
  "defaultThumbnail": "./art/fallback-thumb.png",
  "items": [
    {
      "file": "./art/item1.png",
      "thumbnail": "./art/item1-thumb.png",
      "title": "Optional Title (defaults to filename stem)",
      "address": "simpleledger:... (or destAddr)",
      "public": false,
      "addToGallery": false,
      "url": "https://example.com",
      "description": "About text",
      "nsfw": false,
      "explicit": false,
      "maxCopies": 5,
      "allowResale": true,
      "metadata": {},
      "customData": {}
    }
  ]
}
```

- Max `10` items per manifest/batch (`MAX_ITEMS = 10`).
- `thumbnail` is optional per item — omitted thumbnails are auto-generated via `sharp` for images or resolved via `defaultThumbnail` / bundled icons in `assets/thumbnails/`.
- `metadata.meta` merges shallowly over `{ fileData: [ext || 'unknow'], filePreview: '', emailOwner }`.
- `customData` merges over `{ issuerUrl, nsfw, about, ticker: 'NFT', userData: { currentUrl, templateMetadata: {} } }` (plus `maxCopies` / `allowResale` when set).

---

## 4. Bundled Agent Skill (`skills/token-tiger-cli/SKILL.md`) & Drift Status

`token-tiger-cli-v1/skills/token-tiger-cli/SKILL.md` provides an agent skill covering all 14 commands, global `--json` envelopes, `ERR_*` error codes, environment variables, auto-thumbnails, credit pre-flight, token policies, stdin manifests, bulk job lifecycle, and troubleshooting.

### Previously Logged Drift — Resolved (2026-12-17)
1. **`--tokens-type 65` description (`SKILL.md`):** Updated to accurately describe Type-65 NFT Group + Child NFT projects.
2. **`create-token` filename whitespace bug:** Fixed by migrating `create-token` to `TusUploader` and `buildSafeUploadName()`.
3. **`show-collections` empty sharable table arity:** Fixed to push 5 cells matching the 5 declared columns.
4. **Exit code & JSON automation gap:** Fixed via `bindAction()` (`process.exitCode = 1` on failure) and global `--json` output across all 14 commands.

### Known Remaining Scope (Future Track 1B — Requires `pearson-api` Changes)
- Appended bulk items (`POST /macro/payload/bulk/:batchId/items`) still inherit template metadata/policies from the oldest row in the batch until `pearson-api` supports per-item overrides on append.
- `create-bulk-tokens` / `append-bulk-tokens` remain capped at `MAX_ITEMS = 10` per batch, and `show-bulk-batch --watch` uses HTTP polling rather than SSE/WebSocket push.
