# AGENTS.md — Pearson / Token Tiger Engineering Knowledge Base

Welcome to the **`pearson-knowledge`** workspace. This directory contains the 6 repositories that make up the **Pearson / Token Tiger** Bitcoin Cash (SLP) tokenization platform, plus an LLM-native engineering wiki in `./wiki/`.

## 1. What This Ecosystem Is

- **`pearson-api/`** _(Core Backend — the heart)_: Koa 2 + MongoDB + Helia/IPFS + PSFFPP/P2WDB + BCH/SLP REST API (`:5001`) managing auth, custodial wallets, TUS file uploads, encrypted/public payloads, single & async bulk token minting, mutable data updates, galleries, marketplace, and credits.
- **`payment-api/`**: Koa 2 + MongoDB + Stripe + BCH/ZMQ + Helia JSON-RPC billing microservice (`:5020`) that processes Stripe and Bitcoin Cash credit purchases and credits accounts in `pearson-api`.
- **`token-tiger-v1/`**: Flagship React 18 + Redux web studio consuming both `pearson-api` and `payment-api`.
- **`token-tiger-cli-v1/`**: Node/Commander CLI (14 commands) + AI agent skills (`skills/token-tiger-cli/`) for headless `pearson-api` automation.
- **`tokentiger-collector-spa/`**: React 18 + CRA + Capacitor Android public sharable collection viewer (`share.tokentiger.com`).
- **`tokentiger-embed-app/`**: React 19 + CRA zero-auth embeddable viewer driven by root `config.json` (`npm run copy-config`).

## 2. How to Navigate (Read `./wiki/INDEX.md` First)

1. **Always start with [`./wiki/INDEX.md`](./wiki/INDEX.md)** — it contains a fast `"If you need X, read Y"` routing table and one-line summaries of all 24 wiki pages.
2. For building new applications or writing specs on top of `pearson-api`, read [`./wiki/guides/building-on-pearson-api.md`](./wiki/guides/building-on-pearson-api.md) (includes canonical recipes, constraints, and a Spec Template) and [`./wiki/pearson-api/doc-drift-and-quirks.md`](./wiki/pearson-api/doc-drift-and-quirks.md).
3. For cross-system design, read [`./wiki/architecture/ecosystem-overview.md`](./wiki/architecture/ecosystem-overview.md), [`./wiki/architecture/auth-and-security.md`](./wiki/architecture/auth-and-security.md), and [`./wiki/architecture/end-to-end-flows.md`](./wiki/architecture/end-to-end-flows.md).

## 3. Critical Rules for Agents

- **Code is the source of truth:** Verify any non-trivial assumption directly in source files if a repo has changed since `last_verified` in the wiki page's YAML frontmatter. Do not blindly trust legacy `diagram-docs/`, `dev-docs/`, or inline `@api` comments — known drift is cataloged in [`./wiki/pearson-api/doc-drift-and-quirks.md`](./wiki/pearson-api/doc-drift-and-quirks.md).
- **Zero secrets:** Never copy WIFs, mnemonics, JWT signing secrets, API keys, SMTP passwords, `config/system-user-*.json`, or `token-tiger-cli-v1/user-data/` into `./wiki/` or prompts.
- **Ignore noise/data directories:** Skip `node_modules/`, `.git/`, `build/`, `dist/`, `coverage/`, `.nyc_output/`, `package-lock.json`, `pearson-api/{helia,encrypted-files,files,logs}/`, `payment-api/{.ipfsdata,logs}/`, and `tokentiger-collector-spa/{android,apk}/`.
- **Keep the wiki in sync:** Whenever code changes affect routes, schemas, business invariants, env vars, or client endpoint usage, update the corresponding `./wiki/` pages following [`./wiki/MAINTENANCE.md`](./wiki/MAINTENANCE.md) and bump `last_verified`.
