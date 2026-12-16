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
  - "token-tiger-cli-v1/src/lib/paths.js"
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
tags: ["client", "cli", "commander", "tus", "bulk-tokenization", "pearson-api", "skills"]
last_verified: "2026-12-16"
---

# Client: `token-tiger-cli-v1`

`token-tiger-cli-v1` is an ESM Node.js (v20+) command-line client built with **Commander 12**, **Axios**, **tus-js-client**, and **cli-table** that talks directly to [`pearson-api`](../pearson-api/overview.md). It covers authentication, credit checks, collection management, single and bulk NFT minting, and token export. It does **not** talk to `payment-api`.

---

## 1. Architecture, Config & Local Session

- **Entrypoint:** `token-tiger-cli-v1/token-tiger-cli.js` registers 14 subcommands (`program.name('token-tiger')`) and calls `program.parseAsync(process.argv)`.
- **Command Pattern:** One class per file in `src/commands/` exposing `run(flags)` and `validateFlags(flags)` with instance-property dependency injection for Mocha/Sinon unit tests.
- **Exit Code Caveat:** All command `run()` methods catch errors, log them, and `return 0` rather than setting `process.exitCode = 1` — shell scripts must inspect stdout/stderr instead of relying solely on `$?`.

### Environment Variables (`config/index.js` via `dotenv/config`)

| Env Var | Config Key | Default | Used Today? |
|---|---|---|---|
| `TOKEN_TIGER_API_BASE_URL` | `apiBaseUrl` | `'http://localhost:5001'` | Yes — base URL for all HTTP & TUS calls |
| `TOKEN_TIGER_INBOX_GALLERY` | `inboxGalleryId` | `''` | Yes — optional `POST /gallery/nft/add` in `create-token` only (not listed in `.env.example`; bulk commands resolve inbox gallery server-side) |
| `TOKEN_TIGER_TOKEN` | `defaultToken` | `''` | Defined in config; **not consumed** by any command |
| `TOKEN_TIGER_LOG_LEVEL` | `logLevel` | `'info'` | Defined in config; **not consumed** by any command |

### Local Session File (`src/lib/paths.js`, `src/lib/app-utils.js`)
- Path: `<repoRoot>/user-data/user.json` (**contains live JWT & user object — treat as secret**).
- Written by `login` and `create-user`, and updated in-place by `create-collection`, `create-sharable-collection`, and `create-token` (when auto-creating a default collection).
- Shape: `{ JWT: "<REDACTED>", projects: ["<projectId>", ...], user: { _id, email, projects, nftSharedCollections, ... } }`.

### Shared Libraries (`src/lib/`)
- `paths.js`: ESM-safe resolution of `projectRoot`, `userDataDir`, and `userDataFilePath(name)`.
- `app-utils.js`: `sleep(ms)`, `getSessionInfo('user.json')`, `saveUserData('user.json', data)`.
- `collection-id.js`: `classifyCollectionTokenId(raw)` distinguishes a **24-hex MongoDB ObjectId** (`kind: 'collection'`) from a **numeric string** (`kind: 'sharable'`, matching `nftSharedCollections[].publicId`). Used by `show-collection-tokens` and `export-token`.
- `tus-upload.js`: `TusUploader` (5 MiB chunks, retries `[0, 3000, 5000, 10000]`, streams `fs.createReadStream` with `Authorization: Bearer <jwt>`) + `normalizeUploadName(filePath)` which replaces whitespace with `'-'` to match `pearson-api/src/controllers/rest-api/files/controller.js`.
- `bulk-manifest.js`: Loads/validates JSON bulk manifests (1–10 items, verifies local file & thumbnail existence) and builds `POST /macro/payload/bulk` (`buildCreateItems`) and `POST /macro/payload/bulk/:batchId/items` (`buildAppendItems`) request bodies.
- `cli-util.js`: Wrapper around `shelljs.echo` (boilerplate helper).

---

## 2. All 14 Commands

Invocation: `node token-tiger-cli.js <command> [flags]`

| # | Command | Source File | Flags (`*` = required) | `pearson-api` Calls | Behavior / Notes |
|---|---|---|---|---|---|
| 1 | `info` | `src/commands/info.js` | _(none)_ | _(none)_ | Prints CLI table of `apiBaseUrl` and session login state (`logged in as <email>` or `not logged in`). |
| 2 | `login` | `src/commands/login.js` | `-e, --email*`, `-p, --password*` | `POST /auth` | Saves `{ JWT, projects, user }` to `user-data/user.json`; prints JWT to stdout. |
| 3 | `create-user` | `src/commands/create-user.js` | `-e, --email*`, `-p, --password*` | `POST /users` | Body `{ user: { email, password } }`. Saves session to `user-data/user.json`; prints JWT. |
| 4 | `check-balance` | `src/commands/check-balance.js` | _(none)_ | `GET /users/:userId` | Prints `user.credit.available`. |
| 5 | `create-collection` | `src/commands/create-collection.js` | `-n, --name*`, `-t, --tokens-type <1\|65>` | `POST /projects/` | Body `{ project: { schemaVersion: 1, projectLabel, tokensType? } }`. Appends new `_id` to session. |
| 6 | `create-sharable-collection` | `src/commands/create-sharable-collection.js` | `-n, --name*`, `--public` | `POST /users/share/nft/create` | Body `{ sharableCollection: { collectionLabel, isPublic } }`. Merges returned `user` into session; prints `publicId` and `bchAddress`. |
| 7 | `show-collections` | `src/commands/show-collections.js` | _(none)_ | `GET /projects/`, `GET /users/share/nft/collections/` | Filters `/projects/` client-side by owner/session project IDs and prints two tables (Collections + Sharable collections). |
| 8 | `show-collection-tokens` | `src/commands/show-collection-tokens.js` | `-i, --id*` | 24-hex: `POST /token/project-tokens` `{ projectId }`<br>Digits: `GET /users/share/nft/tokens/:publicId` | Uses `classifyCollectionTokenId`; displays `tokenId`, `qty`, `ticker`/`name`. |
| 9 | `export-token` | `src/commands/export-token.js` | `-c, --collection*`, `-t, --token-id*`, `-a, --address*` | 24-hex: `POST /token/export/project`<br>Digits: `POST /token/export/sharable` | Validates destination starts with `simpleledger:` or `bitcoincash:`. Prints returned txid (`data.result`). |
| 10 | `create-token` | `src/commands/create-token.js` | `-n, --name*`, `-f, --file*`, `-t, --thumbnail*`, `-c, --collection`, `-u, --url`, `-d, --description`, `--nsfw`, `--skip-gallery`, `-p, --public`, `-a, --address` | 1. `GET /projects/` (+ `POST /projects/` if none)<br>2. TUS `/files` (main + thumb)<br>3. `POST /macro/metadata/` (thumb, then main, `ignoreEncryption: true`)<br>4. `POST /token/tokenize-payload/` (`isNFT: true`)<br>5. Optional `POST /gallery/nft/add` | 9-step single NFT mint. Auto-picks last `tokensType === 1` project or creates one named after email local-part. |
| 11 | `create-bulk-tokens` | `src/commands/create-bulk-tokens.js` | `-m, --manifest*`, `-c, --collection`, `-a, --address`, `--gallery`, `--dry-run` | 1. `GET /projects/` (+ `POST /projects/` if none)<br>2. TUS `/files` per item (asset + thumb)<br>3. `POST /macro/payload/bulk` | Queues 1–10 items. `--collection` overrides `manifest.collection`; `--address` is fallback; `--gallery` forces `addToGallery: true` on all items. Prints `batchId` and watch command. |
| 12 | `append-bulk-tokens` | `src/commands/append-bulk-tokens.js` | `-b, --batch*`, `-m, --manifest*`, `--dry-run` | 1. `GET /macro/payload/bulk/:batchId`<br>2. TUS `/files` per item<br>3. `POST /macro/payload/bulk/:batchId/items` | Enforces `existing + new <= 10` locally before uploading. Sends only `{ originalFileName, thumbnailFileName, title }` per item (batch inherits rest from oldest row). |
| 13 | `show-bulk-batch` | `src/commands/show-bulk-batch.js` | `-b, --batch*`, `--watch`, `--interval <sec=15>`, `--timeout <sec=0>` | `GET /macro/payload/bulk/:batchId` | Prints status counts and per-item table (`Title`, `Status`, `Payload`, `Txid`, `Error`). `--watch` polls until all items are `completed` or `failed`. |
| 14 | `show-bulk-jobs` | `src/commands/show-bulk-jobs.js` | `--status <queued\|processing\|completed\|failed>`, `--project <id>` | `GET /macro/payload/bulk/user/:userId` | Passes `status` & `projectId` query params; prints Batches summary table and Jobs detail table. |

---

## 3. Bulk Manifest Format (`src/lib/bulk-manifest.js`)

```json
{
  "collection": "<optional 24-hex projectId>",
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
      "metadata": {},
      "customData": {}
    }
  ]
}
```

- Max `10` items per manifest/batch (`MAX_ITEMS = 10`).
- `metadata.meta` merges shallowly over `{ fileData: [ext || 'unknow'], filePreview: '', emailOwner }`.
- `customData` merges over `{ issuerUrl, nsfw, about, ticker: 'NFT', userData: { currentUrl, templateMetadata: {} } }`.

---

## 4. Bundled Agent Skill (`skills/token-tiger-cli/SKILL.md`) & Observed Drift

`token-tiger-cli-v1/skills/token-tiger-cli/SKILL.md` provides a ready-made agent skill covering all 14 commands, environment variables, manifest validation rules, bulk job lifecycle, HTTP API table, and troubleshooting. Cross-checking it against `pearson-api` and `token-tiger-cli-v1` code reveals two minor inaccuracies:

1. **`--tokens-type 65` description (`SKILL.md:161`):** `SKILL.md` describes `-t 65` as `"65 for fungible tokens, depending on server support"`. In `pearson-api`, `tokensType: 1` is standard SLP Type-1 (fungible or single-unit NFT), whereas `tokensType: 65` creates a **Type-65 NFT Group + Child NFT** project (`pearson-api/src/use-cases/project-use-cases.js`, `token-use-cases.js`).
2. **Filename space normalization bug in `create-token` (`src/commands/create-token.js:457`):** Unlike `src/lib/tus-upload.js` (used by bulk commands), `create-token`'s inline `tusUpload()` returns raw `path.basename(filePath)` instead of replacing whitespace with `'-'`. Because `pearson-api`'s TUS server normalizes spaces to hyphens on disk, `create-token` will fail to locate uploaded files whose filenames contain spaces.
3. **Empty sharable table arity (`src/commands/show-collections.js:136`):** `sharableTable` declares 5 columns (`Id`, `Label`, `BCH address`, `public`, `hidden`), but pushes only 4 cells when `sharableList` is empty.
