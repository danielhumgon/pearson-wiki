---
title: "Wiki Maintenance & Contribution Rules"
scope: "guides"
repos: ["pearson-api", "payment-api", "token-tiger-v1", "token-tiger-cli-v1", "tokentiger-collector-spa", "tokentiger-embed-app"]
source_files: []
tags: ["maintenance", "governance", "llm", "standards", "frontmatter"]
last_verified: "2026-12-16"
---

# Wiki Maintenance & Contribution Rules

This wiki (`./wiki/`) is the canonical engineering reference for LLMs and engineers working across the Pearson / Token Tiger ecosystem. Follow these rules whenever updating, expanding, or auditing documentation.

---

## 1. Core Principles

1. **Code is always the source of truth.** Never document behavior solely from existing repo docs (`diagram-docs/`, `dev-docs/`, inline `@api` apidoc comments) without verifying against the actual routers, controllers, use-cases, models, and adapters. When docs disagree with code, document the **code behavior** and log the discrepancy in [`doc-drift-and-quirks.md`](./pearson-api/doc-drift-and-quirks.md) (or the relevant repo page).
2. **Zero secrets.** Never paste API keys, JWT signing secrets, WIFs, BIP39 mnemonics, SMTP passwords, `swarm.key`, `config/system-user-*.json`, `token-tiger-cli-v1/user-data/`, or real `.env` values. Always use `<REDACTED>` placeholders and document only env var names, shapes, and defaults.
3. **Exact citations.** Reference files with workspace-relative paths (`pearson-api/src/use-cases/token-use-cases.js`) and line numbers where highlighting bugs or non-obvious behavior.
4. **Small, focused pages.** Keep pages concise and structured (tables, Mermaid diagrams, field specs). Split large route catalogs into sub-files (as done under `wiki/pearson-api/api/`) rather than creating giant monoliths.
5. **Relative links only.** Link between wiki pages using relative paths (`../pearson-api/data-models.md`) so links resolve offline and in any editor/viewer.

---

## 2. Required YAML Frontmatter Schema

Every `.md` file inside `wiki/` **must** start with this exact frontmatter block:

```yaml
---
title: "Human-readable Page Title"
scope: "pearson-api | payment-api | clients | architecture | guides"
repos: ["pearson-api"]
source_files:
  - "pearson-api/src/..."
tags: ["tag1", "tag2"]
last_verified: "YYYY-MM-DD"
---
```

- `scope`: One of `pearson-api`, `payment-api`, `clients`, `architecture`, or `guides`.
- `repos`: List of workspace repo folder names covered by the page.
- `source_files`: Exact workspace-relative file paths read to verify the page.
- `last_verified`: ISO date (`YYYY-MM-DD`) of the latest verification against source code.

---

## 3. When & How to Update the Wiki

| Code Change | Wiki Pages to Update |
|---|---|
| Added/changed `pearson-api` route, middleware, or controller | `wiki/pearson-api/rest-api-reference.md`, the relevant `wiki/pearson-api/api/*.md` subfile, and `wiki/clients/endpoint-usage-matrix.md` |
| Changed Mongoose model or Entity field | `wiki/pearson-api/data-models.md` (or `wiki/payment-api/overview-and-architecture.md`) + `wiki/architecture/glossary.md` if domain terminology changed |
| Changed business logic, credit cost, or background timer | `wiki/pearson-api/use-cases-and-business-logic.md`, `wiki/pearson-api/chatbot-and-background-jobs.md`, `wiki/architecture/end-to-end-flows.md`, `wiki/guides/building-on-pearson-api.md` |
| Fixed a known security bug or quirk | Remove/update the entry in `wiki/pearson-api/doc-drift-and-quirks.md` and `wiki/architecture/auth-and-security.md` |
| Added/changed env var or startup behavior | `wiki/pearson-api/overview.md` or `wiki/payment-api/overview-and-architecture.md` + `wiki/architecture/ecosystem-overview.md` |
| Client adds/removes an API call or feature | `wiki/clients/<client>.md` + `wiki/clients/endpoint-usage-matrix.md` |
| Added a new repo or new app built on `pearson-api` | Create `wiki/clients/<new-app>.md` (or `wiki/specs/<spec>.md`), add it to `wiki/architecture/ecosystem-overview.md`, `wiki/clients/endpoint-usage-matrix.md`, and `wiki/INDEX.md` |

---

## 4. Verification Checklist (Run After Substantive Wiki Edits)

- [ ] **Frontmatter valid:** Every page in `wiki/` has valid YAML frontmatter with an updated `last_verified` date.
- [ ] **Route parity:** Every mounted router in `pearson-api/src/controllers/rest-api/index.js` and `payment-api/src/controllers/rest-api/index.js` matches the documented tables.
- [ ] **Zero secrets:** Search `wiki/` and `AGENTS.md` for WIF prefixes (`L`/`K`/`5` 51-52 char base58), `sk_live_`, `sk_test_`, `sk-`, `pk_live_`, `Bearer `, SMTP passwords, and 12-word mnemonics.
- [ ] **Index completeness:** Every `.md` file under `wiki/` is listed in [`wiki/INDEX.md`](./INDEX.md).
- [ ] **Link integrity:** Every relative Markdown link across `AGENTS.md` and `wiki/**/*.md` resolves to an existing file on disk.

---

## 5. Conflict Resolution

If two wiki pages disagree:
1. Check `last_verified` dates first, then inspect the authoritative `source_files` directly in the codebase.
2. Update **both** wiki pages to match current code (never leave contradictory notes across `pearson-api/`, `architecture/`, and `clients/`).
3. If an ambiguity cannot be resolved from code alone (e.g., external deployment config outside the workspace such as PM2 configs or production MongoDB ports), explicitly mark it as **"External deployment assumption — not verified in workspace"** rather than guessing.
