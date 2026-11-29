# CLAUDE.md (bitstreamott/spec, public)

Public contracts: `openapi/admin.yaml` (admin API), `client-api.md` (Xtream compatible client API), `modules/` (JSON schemas).
Workspace layout: see `../CLAUDE.md`. Consumers: `../core` (contract tests read `../spec/openapi/admin.yaml`), `../web` (`pnpm sync:spec` copies it), `../docs` (embeds it in the API reference).

- A change here is an API change: core, web and docs follow. Tag a release (`v0.x.y`) and bump the pins (web `scripts/sync-spec.mjs`, core `deploy/release-pins.txt`).
- Lint: `npx -y @redocly/cli@1.34.5 lint --extends=minimal openapi/admin.yaml`.
- Plain human language, short sentences, no em dashes. Never mention private core internals (package paths are fine, code is not).
