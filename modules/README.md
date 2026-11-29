# Bitstream module contract (protocol 1)

Public contract for third party modules. Design and reasons: `docs/research/modules-design.md`. Guide: `docs/guides/first-module.md`.

A module is a zip with `module.json` (schema: `manifest.schema.json`), an optional backend executable per platform and an optional frontend ES module.

## Backend transport

- bs-control starts `backend.exec["<goos>/<goarch>"]` with the module folder as working directory and a clean environment (`PATH`, `HOME`, `BS_MODULE_ID`).
- JSON-RPC 2.0, one JSON object per line, UTF-8, on stdin (control to module) and stdout (module to control). Max 16 MiB per message.
- stderr lines are kept in the module log (last 500, 24 h). Never write anything else than JSON-RPC to stdout.
- Both sides send requests. Ids are chosen by the sender and only need to be unique among its pending requests.
- Errors use JSON-RPC error objects (`-32601` unknown method, `-32602` bad params, `-32000` anything else).
- The control closes stdin to stop the module and kills it 5 s later.

## Control to module

| Method | Params | Result | Deadline |
|---|---|---|---|
| `init` | `{"protocol": 1, "module_id": "hello", "version": "1.0.0", "bitstream_version": "1.0.0", "settings": {}, "data_version_from": null}` | `{}` | 10 s |
| `filter` | `{"hook": "<name>", "data": {...}}` | `{"data": {...}}`, or `{"allow": bool, "reason": "..."}` for `play.authorize` | manifest `timeout_ms`, default 200 ms |
| `event` | `{"id": "1732800000000-0", "type": "line.created", "at": "2026-11-28T12:00:00Z", "data": {...}}` | `{}` | 5 s |
| `http` | `{"method": "GET", "path": "/stats", "query": "a=1", "headers": {"content-type": "application/json"}, "body": "", "user": {"id": 1, "username": "admin", "role": "admin"}, "client": false, "ip": "203.0.113.5"}` | `{"status": 200, "headers": {"content-type": "application/json"}, "body": "{...}"}` | 10 s |
| `job` | `{"name": "tick"}` | `{}` | 60 s |

`data_version_from` is `null` on a fresh install, else the `data_version` the module had before (an upgrade when it is lower than the new manifest's). `http.path` is the part after `/api/v1/modules/<id>/api` (admin routes, `client: false`, `user` set) or after `/m/<id>` (client routes, `client: true`, `user: null`). `body` is the raw request or response body as a string.

## Module to control

| Method | Params | Result |
|---|---|---|
| `api` | `{"method": "GET", "path": "/streams/1", "query": "", "body": null}` | `{"status": 200, "body": <JSON>}` |
| `kv.get` | `{"key": "k"}` | `{"value": <JSON or null>}` |
| `kv.set` | `{"key": "k", "value": <JSON>}` | `{}` |
| `kv.delete` | `{"key": "k"}` | `{}` |
| `kv.list` | `{"prefix": "notes:"}` | `{"items": [{"key": "notes:1", "value": <JSON>}]}` |
| `log` (notification, no id) | `{"level": "info", "msg": "text"}` | none |

`api` runs the admin API (`spec/openapi/admin.yaml`, path relative to `/api/v1`) as the module's own API key: the scopes in `permissions`, 600 requests per minute, audited, never allowed to do what needs a signed in person (2FA, passwords, API keys, modules). KV: keys up to 200 characters, values up to 64 KiB, 10 000 keys per module.

## Filters

Chained in module id order: each module gets the previous module's output. A module that fails or misses the deadline is skipped (fail-open), unless its manifest says `"fail_closed": true`, then the request fails (`play.authorize`: denied).

| Hook | Data | Schema |
|---|---|---|
| `playlist` | `{"line": {"id", "username"}, "type": "m3u" or "m3u_plus", "entries": [{"kind", "id", "name", "tvg_id", "logo", "group", "url"}]}`. `kind`: live, radio, created, movie, episode. `url` holds `{username}` and `{password}` placeholders; modules never see line passwords. Return the entries to write (filter, rename, reorder, add). | `filter-playlist.schema.json` |
| `player_api` | `{"line": {"id", "username"}, "action": "login" or the get_* action, "body": <the JSON response>}`. Return the new `body`. | `filter-player_api.schema.json` |
| `play.authorize` | `{"line": {"id", "username"}, "kind": "live" or "radio" or "movie" or "episode", "content_id", "ip", "user_agent", "country", "asn"}`. Return `{"allow", "reason"}`; the first deny wins and the viewer gets 403 with the reason. | `filter-play.authorize.schema.json` |

## Events

At-least-once: the same event can arrive twice after a crash; use `id` to dedupe.

| Type | Data | Schema |
|---|---|---|
| `line.created` | `{"line_id", "username", "owner_id", "package_id", "exp_date", "max_connections", "trial"}` | `event-line.created.schema.json` |
| `stream.failed` | `{"stream_id", "node_id", "state": "error", "reason", "error"}` | `event-stream.failed.schema.json` |
| `stream.failover` | `{"stream_id", "node_id", "state": "fallback", "source_index", "reason"}` | `event-stream.failover.schema.json` |

## Frontend

`ui.entry` is one ES module. It must not bundle Vue: use `window.bitstream.vue`. It calls `window.bitstream.register("<id>", (sdk) => {...})`. The SDK (`web/src/modules/sdk.ts`) is documented in `docs/reference/modules.md`.
