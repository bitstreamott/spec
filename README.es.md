# bitstreamott/spec

[English](README.md) | [Português](README.pt-BR.md) | **Español**

Contratos públicos de [Bitstream](https://github.com/bitstreamott/bitstream).

| Archivo | Qué es |
|---|---|
| `openapi/admin.yaml` | API de admin (OpenAPI 3.1). El panel web y las integraciones usan solo esta. |
| `client-api.md` | API de clientes compatible con Xtream (`player_api.php`, `get.php`, `xmltv.php`, URLs de stream). |
| `modules/` | Schemas JSON del manifiesto, los hooks y los eventos de los plugins. |

Documentación visual: https://bitstreamott.github.io/docs/reference/admin-api

## Versiones

Los tags como `v0.1.0` marcan una versión del contrato. bitstreamott/web fija
un tag (`scripts/sync-spec.mjs`), y el release de core también fija uno.
Cambia la API aquí primero, crea el tag y después actualiza las versiones fijadas.

Validar localmente: `npx -y @redocly/cli@1.34.5 lint --extends=minimal openapi/admin.yaml`

## Licencia

GNU Affero General Public License v3.0 only. Ver [LICENSE](LICENSE).
