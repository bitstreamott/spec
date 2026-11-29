# bitstreamott/spec

[English](README.md) | **Português** | [Español](README.es.md)

Contratos públicos do [Bitstream](https://github.com/bitstreamott/bitstream).

| Arquivo | O que é |
|---|---|
| `openapi/admin.yaml` | API de admin (OpenAPI 3.1). O painel web e as integrações usam só esta. |
| `client-api.md` | API de clientes compatível com Xtream (`player_api.php`, `get.php`, `xmltv.php`, URLs de stream). |
| `modules/` | Schemas JSON do manifesto, dos hooks e dos eventos dos plugins. |

Documentação visual: https://bitstreamott.github.io/docs/reference/admin-api

## Versões

Tags como `v0.1.0` marcam uma versão do contrato. O bitstreamott/web fixa uma
tag (`scripts/sync-spec.mjs`), e o release do core também fixa uma. Mude a API
aqui primeiro, crie a tag e depois atualize as versões fixadas.

Validar localmente: `npx -y @redocly/cli@1.34.5 lint --extends=minimal openapi/admin.yaml`

## Licença

GNU Affero General Public License v3.0 only. Veja [LICENSE](LICENSE).
