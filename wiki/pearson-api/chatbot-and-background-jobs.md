---
title: "pearson-api Chat-Bot, Timers & Operational Scripts"
scope: "pearson-api"
repos: ["pearson-api"]
source_files:
  - "pearson-api/src/controllers/timer-controllers.js"
  - "pearson-api/bin/server.js"
  - "pearson-api/src/controllers/chat-bot/index.js"
  - "pearson-api/src/controllers/chat-bot/commands/index.js"
  - "pearson-api/src/controllers/chat-bot/commands/login.js"
  - "pearson-api/src/controllers/chat-bot/commands/collections.js"
  - "pearson-api/src/controllers/chat-bot/commands/make-token.js"
  - "pearson-api/src/controllers/chat-bot/commands/help.js"
  - "pearson-api/src/controllers/chat-bot/commands/util.js"
  - "pearson-api/util/export-import-db/export.js"
  - "pearson-api/util/export-import-db/import.js"
  - "pearson-api/util/gallery/seed-local-public-gallery.js"
  - "pearson-api/util/users/add-credits.js"
  - "pearson-api/util/pin-migration/psffpp-pin.js"
  - "pearson-api/database/README.md"
tags: ["pearson-api", "timers", "background-jobs", "telegram", "chat-bot", "ops", "scripts"]
last_verified: "2026-12-16"
---

# `pearson-api` Chat-Bot, Background Timers & Operational Scripts

## Background Timers & Workers

`pearson-api` runs **5 periodic background intervals** in-process: 4 managed by `TimerControllers` (`pearson-api/src/controllers/timer-controllers.js`, started unconditionally inside its constructor when `Controllers` is instantiated) and 1 started in `pearson-api/bin/server.js`.

| Timer | Interval | Source | Action & Failure Behavior |
| --- | --- | --- | --- |
| `reconnectPinService` | Every **2 min** (`120000` ms) | `timer-controllers.js:48,63-74` | Calls `adapters.ipfs.connectToPinP2WDBSrvc()` to keep libp2p connected to `config.p2wdbPinSrvc`. Catches errors silently (`return false`). *Fails every tick if `USE_HELIA` is false (method missing on `IPFSJS`).* |
| `reconnectPSFFPPService` | Every **2 min** (`120000` ms) | `timer-controllers.js:49,80-91` | Calls `adapters.ipfs.connectToPinPSFFPPSrvc()` to stay peered with `config.psffppPinSrvc`. *Fails every tick if `USE_HELIA` is false.* |
| `rebootApp` | Every **1 hour** (`3600000` ms) | `timer-controllers.js:50,96-125` | Computes current hour in **UTC-4**; if `UTCHour === 3`, calls `process.exit()` to free memory, assuming PM2 will restart the process! |
| `processBulkQueue` | Every **15 sec** (`15000` ms) | `timer-controllers.js:51,130-145` | Clears its own interval before running, calls `useCases.bulkPayload.processNextQueuedItem()`, and restarts the 15s interval in `finally` (prevents overlapping ticks). |
| `shadowUserSweep` | Every **24 hours** (`86400000` ms) | `bin/server.js:102-108` | Calls `sweep.shadowUserSweep(30)` (`adapters/sweep.js`), deleting `ShadowUser` records older than 30 days. |

### In-Process Retry Queues (`@chris.troutner/retry-queue-commonjs`)

Three adapters/use-cases serialize blockchain writes through in-memory retry queues (lost on restart):
1. **`MetadataUseCases.retryQueue`** (`metadata-use-cases.js:41,670`): serializes project wallet top-ups (`fundingQueue`, 3s sleep per tx) from main app WIF.
2. **`PinQueue.retryQueue`** (`adapters/pin-queue.js:36,85`): serializes P2WDB pin claims paid by `config.pinQueueWif`.
3. **`PSFFPPAdapter.retryQueue`** (`adapters/psffpp.js:23,135`): serializes PSFFPP staging uploads + pin claims (`retryPeriod: 20000` ms) paid by `config.psffppWIF`.

> **Operational warning:** `TimerControllers.stopTimers()` only clears `reconnectPinServiceHandle` and `processBulkHandle` — it forgets to clear `reconnectPSFFPPServiceHandle` and `rebootAppHandle`. Also, `TimerControllers` starts all 4 intervals even when `PEARSON_ENV=test`!

---

## Telegram Chat-Bot (`src/controllers/chat-bot/`)

> **Status: Disabled in `pearson-api`.** `bin/server.js:76` comments out `controllers.telegramChatBot.startBot()` with the note: *"The telegram bot has been moved to its own repository."* The controller class is still instantiated in `src/controllers/index.js:29` (which validates `config.botTelegramToken` exists).

| File | Command / Role | Actual Implementation State |
| --- | --- | --- |
| `chat-bot/index.js` | Main `Bot` controller | Creates `node-telegram-bot-api` (`polling: true`), maintains in-memory `botState.usersData = {}`, registers `/start`, `/help`, `/login`, `/collections`, `/maketoken` |
| `chat-bot/commands/index.js` | Stale duplicate `Bot` file | Dead copy trying to `require('./commands/start')` (file does not exist) |
| `chat-bot/commands/help.js` | `/start`, `/help` | Sends usage guide; deletes both user and bot messages after 10s if invoked in a public group |
| `chat-bot/commands/login.js` | `/login <email> <password>` | Enforces DM-only (`itsAPrivateMessage`); deletes message & warns in groups; authenticates via `useCases.user.authUser(email, password)` and stores user in `botState.usersData[msg.from.id]` |
| `chat-bot/commands/collections.js` | `/collections` | **Stub** — replies `'Interaction with /collections command!'` |
| `chat-bot/commands/make-token.js` | `/maketoken` | **Stub** — replies `'Interaction with /maketoken command!'` |
| `chat-bot/commands/util.js` | `BotCommandUtil` | `itsAPrivateMessage()` deletes non-private command messages; `deleteBotSpam()` auto-deletes group messages after 10s |

---

## Operational Scripts (`util/` & `database/`)

`pearson-api/database/` is simply the MongoDB Docker volume mount point (`docker-compose.yml` maps `./database:/data/db`).

`pearson-api/util/` contains 25 standalone Node.js admin scripts connecting directly to MongoDB via Mongoose:

| Group | Scripts | Purpose & Caveats |
| --- | --- | --- |
| **DB Backup / Restore** | `util/export-import-db/export.js`, `import.js` | Dumps/loads `./db-backup.json` for 8 collections (`Users`, `Metadatas`, `Projects`, `ShadowUsers`, `Lists`, `Chats`, `Gallery`, `Tokens`). **Caveats:** Hardcodes `process.env.PEARSON_ENV = 'production'`, omits `BulkPayload`, and `import.js` monkey-patches `isModified` to preserve bcrypt hashes without re-hashing. |
| **Gallery Curation & Seeding** | `util/gallery/create-gallery.js`, `add-token.js`, `remove-token.js`, `move-token.js`, `show-tokens.js`, `seed-local-public-gallery.js` | Manual curation tools for moving tokens from the `"inbox"` gallery to the public gallery. `seed-local-public-gallery.js` idempotently seeds a `'Local public gallery'` with 6 sample tokens for local Explore page testing. |
| **User Management** | `util/users/getUsers.js`, `createUsers.js`, `show-credits.js`, `add-credits.js`, `delete-all-test-users.js` | `add-credits.js` adds credits by `EMAIL` & `CREDITS` env vars (defaults `PEARSON_ENV=production`). `delete-all-test-users.js` is wired to `npm run prep-test`. |
| **Shadow Users** | `util/shadow-users/getShadowUsers.js`, `createUsers.js`, `delete-all-test-users.js` | Inspect/seed/clean shadow users. |
| **Metadata & Projects** | `util/metadata/getAllMetadata.js`, `getMetadata.js`; `util/projects/getProjects.js` | Quick CLI inspection of MongoDB records. |
| **Pin Migration (P2WDB -> PSFFPP)** | `util/pin-migration/get-p2wdb-data.js`, `psffpp-pin.js` | One-off migration reading `pinData.json`, checking `https://files.tokentiger.com/ipfs/pin-status/<cid>`, uploading to `https://stage-file.tokentiger.com/ipfs/upload`, and broadcasting raw `00510000` PSFFPP OP_RETURN pin claims interactively in batches of `LIMIT` (default 10). |
| **DB Wipe** | `util/wipe-test-db.js`, `util/wipe-db.md` | Drops test database. *(Note: `wipe-db.md` still references outdated DB name `koa-server-dev`.)* |
