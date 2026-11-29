<p align="center"><img src=".github/assets/banner.png" alt="Bitstream: IPTV and streaming panel" width="100%"></p>

# bitstreamott/spec

**English** | [Português](README.pt-BR.md) | [Español](README.es.md)

Public contracts of [Bitstream](https://github.com/bitstreamott/bitstream).

| File | What |
|---|---|
| `openapi/admin.yaml` | Admin API (OpenAPI 3.1). The web panel and integrators use only this. |
| `client-api.md` | Xtream compatible client API (`player_api.php`, `get.php`, `xmltv.php`, stream URLs). |
| `modules/` | JSON schemas of the module manifest, hooks and events. |

Rendered docs: https://bitstreamott.github.io/docs/reference/admin-api

## Versioning

Tags like `v0.1.0` mark a contract release. bitstreamott/web pins one tag
(`scripts/sync-spec.mjs`), and the core release pins one too. Change the API
here first, tag it, then bump the pins.

Lint locally: `npx -y @redocly/cli@1.34.5 lint --extends=minimal openapi/admin.yaml`

## License

GNU Affero General Public License v3.0 only. See [LICENSE](LICENSE).
