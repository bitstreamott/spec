# Bitstream module contract (protocol 2)

Public contract for third party modules. Design and reasons: `docs/research/modules-design.md`. Guide: `docs/guides/first-module.md`.

A module is a zip with `module.json` (schema: `manifest.schema.json`), an optional backend executable per platform and an optional frontend ES module.

## Backend transport

- bs-control starts `backend.exec["<goos>/<goarch>"]` with the module folder as working directory and a clean environment (`PATH`, `HOME`, `BS_MODULE_ID`, `BS_DATA_DIR`, and `BS_PYTHON` when the manifest asks for Python).
- JSON-RPC 2.0, one JSON object per line, UTF-8, on stdin (control to module) and stdout (module to control). Max 16 MiB per message.
- stderr lines are kept in the module log (last 500, 24 h). Never write anything else than JSON-RPC to stdout.
- Both sides send requests. Ids are chosen by the sender and only need to be unique among its pending requests.
- Errors use JSON-RPC error objects (`-32601` unknown method, `-32602` bad params, `-32000` anything else).
- The control closes stdin to stop the module and kills it 5 s later.

## Files

`BS_DATA_DIR` is a folder of the module on the server. It can write files there and run programs from there. An update keeps it. Uninstalling deletes it, unless the admin chooses to keep the data. It is not part of the panel backup and each panel machine has its own, so keep what must not be lost in `kv.*`. The module folder itself is replaced on every update: do not write there.

## Python

From Bitstream 0.7.0. The manifest says which version it needs:

```json
"requires": { "python": "3.12" },
"backend": { "exec": { "linux/amd64": "backend/main.py", "linux/arm64": "backend/main.py" } }
```

- Versions: `3.11`, `3.12`, `3.13`, `3.14`. Nothing else can be asked for.
- The panel uses `/usr/bin/python3.12` (or `/usr/local/bin`) when it is there and complete. If not, it downloads a build fixed by its sha256 to its own folder before it installs the plugin. It never changes the Python of the server.
- A backend file that ends in `.py` is started with that Python. A backend in another language finds it in `BS_PYTHON`, for example to run a script it saved in `BS_DATA_DIR`.
- Modules next to the script can be imported.
- stdout carries JSON-RPC only. Use `print(..., file=sys.stderr)` for the log, and give other programs their own stdout.
- An older panel refuses a manifest with `requires`. Set `"bitstream": ">=0.7.0 <2.0.0"`.

### Python libraries

The panel installs libraries from PyPI for the plugin. Each one is declared twice: to be installed, and to be removed on uninstall.

```json
"requires": {
  "python": "3.12",
  "python_packages": { "requests": "2.32.3", "certifi": "2024.8.30", "charset-normalizer": "3.4.0", "idna": "3.10", "urllib3": "2.2.3" }
},
"uninstall": { "python_packages": ["requests", "certifi", "charset-normalizer", "idna", "urllib3"] }
```

- Names are in lowercase with `-`. Versions are exact. At most 60.
- The two lists must have the same names. If not, the manifest is refused.
- Only what is declared is downloaded. A dependency that is not declared stops the install, and the error names it. `pip freeze` in a clean venv gives the full list.
- Only ready made packages (wheels) are used. Nothing is compiled on the server.
- They are installed before the plugin changes. When one fails, the install stops with `python_packages_failed` and the reason. An update that fails leaves the old version running.
- They live in the folder of the plugin, one set per version. The server and the other plugins do not see them. Uninstalling removes them, also when the data is kept.
- `BS_PYTHON` is the Python that has them, so scripts saved in `BS_DATA_DIR` can import them too.
- `pip install` inside the plugin downloads nothing: `PIP_NO_INDEX` is set.

## Part that runs on servers

From Bitstream 0.7.0. A channel runs on a server, and some work must be done there: with the address of that server and its programs. The manifest names a program for the servers and the filters it answers:

```json
"servers": {
  "exec": { "linux/amd64": "server/main.py", "linux/arm64": "server/main.py" },
  "filters": ["stream.url"],
  "calls": ["check"]
}
```

- It needs `filters`, `calls` or one of the permissions `servers:channels` and `servers:panel` (see below). Only `stream.url` can run on servers for now. It must also be in `hooks.filters`, with its `timeout_ms`.
- With more than one server, the admin chooses the servers in the install screen, also in the update that brings this part. They can be changed later. A server outside the list never runs the plugin, and the panel does not run it in its place: the channel goes to its next source.
- Each server gets the signed package from the panel and checks it. It installs the Python and the libraries of `requires`, one set per server.
- The program speaks the protocol of the backend: `init`, with `settings` and `node_id`, `filter` and `call`. It can send `log` and, with a permission, `channel.*`, `kv.*` and `screen.send`. Every other call answers `-32601`: `api`, `secret.*` and `catalog.*` exist only in the backend.
- `settings` go to the chosen servers, passwords included. `BS_DATA_DIR` is a folder on that server. It goes away when the server leaves the list.
- The program can read its own package, its Python, the system folders and `/opt/bitstream/ffmpeg`. It can write only in `BS_DATA_DIR` and in the temporary folder. The same goes for what it starts. This needs Linux 5.13 or newer. On an older kernel `calls` are refused.
- A plugin can have only this part, without `backend`, when it has no other filter, event or job.

### Calls

The backend asks the servers with `server.call`:

```json
{"jsonrpc":"2.0","id":5,"method":"server.call","params":{"node_id":3,"call":"check","data":{"args":["news","1080"]},"timeout_ms":25000}}
{"jsonrpc":"2.0","id":5,"result":{"results":[{"node_id":3,"name":"LB 3","ok":true,"data":{"code":0},"error":"","ms":812}]}}
```

- Without `node_id` it runs on every server of the plugin at the same time.
- `timeout_ms` goes from 1000 to 300000. The default is 25000.
- `data` is any JSON up to 1 MiB. The answer of a server can have up to 4 MiB.
- One plugin runs up to 32 calls at the same time on a server. More than that come back as `busy`.
- `server.list` answers `{"servers":[{"id","name","state","error"}]}`: the servers the plugin is on.
- `server.set_nodes` with `{"node_ids":[1,3]}` replaces the servers the plugin is on, and answers like `server.list`. It needs the permission `servers:choose`, shown at install. `node_ids` is required: `[]` takes the plugin off every server. A proxy or an unknown server is an error and nothing changes. It only acts on the plugin itself. To know the ids of all servers, use `GET /nodes` with the scope `nodes:read`.
- Outside the plugin, `POST /modules/{id}/call` of the admin API does the same, up to 25 seconds, with the scope `modules:call`.

The program on the server gets:

```json
{"jsonrpc":"2.0","id":9,"method":"call","params":{"call":"check","data":{"args":["news","1080"]},"timeout_ms":25000}}
{"jsonrpc":"2.0","id":9,"result":{"data":{"code":0}}}
```

### Control the channels of the server

From Bitstream 0.9.0, on the panel and on the server. With the permission `servers:channels`, shown at install, the program on the server controls the channels of that server. It talks to bs-node on the same machine and the panel is not asked, so it works the same when the panel is away. A plugin with this permission needs neither `filters` nor `calls`.

| Call | Params | Result |
|---|---|---|
| `channel.list` | `{}` | `{"channels": [...]}` |
| `channel.get` | `{"stream_id": 7}` | the channel, plus `sources` (what plays now), `panel_sources`, `input_args`, `stats` and `log` (last lines of FFmpeg) |
| `channel.set_sources` | `{"stream_id": 7, "sources": [...], "now": true}` | `{"changed": bool}` |
| `channel.clear_sources` | `{"stream_id": 7, "now": true}` | `{"changed": bool}` |
| `channel.start`, `channel.stop`, `channel.restart` | `{"stream_id": 7}` | `{}` |

A channel has `stream_id`, `name`, `state` (`starting`, `running`, `stalled`, `backoff`, `stopped`), `source_index`, `error`, `reason`, `restarts`, `on_demand`, `viewers`, `relayed` (the picture comes from the parent server) and `plugin` (the plugin that gives its sources, or empty).

```json
{"jsonrpc":"2.0","id":1,"method":"channel.set_sources","params":{"stream_id":7,"sources":[
  {"url":"https://example.com/live.m3u8","user_agent":"Player/1.0","headers":{"Referer":"https://example.com/"},"input_args":["-probesize","500000"]},
  {"url":"http://127.0.0.1:9000/7.ts"}]}}
{"jsonrpc":"2.0","id":1,"result":{"changed":true}}
```

- `sources` has 1 to 20 items, in order of preference. They take the place of the sources of the panel. To keep those as a backup, put them at the end: `channel.get` gives them in `panel_sources`.
- `input_args` accepts the same FFmpeg options as the channel form. `variant` and `audio_variant` choose the quality and the audio of a DASH source.
- `like` is the position, from 1, of a source of the panel. The new source then uses the connection limit and the network options (proxy) of that one. Without it, it has none.
- With `now: false` the channel changes at its next start or failure. With `now: true`, the default, a channel on air restarts its input at once and the viewers stay connected.
- The sources stay until the plugin gives them back, is turned off or leaves the server, or an admin edits the sources of the channel. A restart of bs-node or of the plugin keeps them.
- They exist only on this server. The panel still shows its own list, and the log of the channel says which plugin changed it. The filter `stream.url` is not called for them.
- A channel takes sources from one plugin at a time. 24/7 channels refuse, and channels in direct mode are not here.
- `channel.stop` stops the channel until somebody opens it or starts it.

The program gets events, in order, one at a time, each with 5 seconds to answer:

- `channel.status`: a channel started, failed, came back, changed its source or stopped. `data` has `stream_id`, `state`, `source_index`, `error` and `reason`.
- `channel.sources_cleared`: an admin edited the sources, or the channel left this server. `data` has `stream_id`. The sources of the plugin are gone.

An event that is not answered is not sent again. After a start, ask `channel.list` for the state of now.

`init` also brings `ffmpeg` and `ffprobe`, the paths of the default build of the server. The program can run them with any option and offer the result to a channel on an address such as `http://127.0.0.1:9000/7.ts`.

During a gradual update of bs-node, the new version starts with a copy of `BS_DATA_DIR` (up to 1 GiB for each plugin) and of the sources, taken when the update starts. The old version keeps running the plugin until its last viewer leaves, so for a while there are two copies of the program, each with its own channels.

### Use the panel from the server

From Bitstream 0.9.0, on the panel and on the server. With the permission `servers:panel`, shown at install, the program on the server uses the storage of the module in the panel and sends messages to its screen. The backend is not in the way, and a module without a backend can do it too.

| Call | Does |
|---|---|
| `kv.get`, `kv.set`, `kv.delete`, `kv.list` | The same storage as the backend, with the same limits. |
| `screen.send` | `{"data": <JSON>}`: a message to the open screens of the module, which get it with `sdk.servers.onMessage` within about 2 seconds. |

```json
{"jsonrpc":"2.0","id":2,"method":"screen.send","params":{"data":{"stream_id":7,"progress":50}}}
{"jsonrpc":"2.0","id":2,"result":{}}
```

- All the servers share the storage, and the last write stays. Put `node_id` of `init` in the key of what belongs to one server.
- When the panel is away the call fails with the code `-32001`: try again later. What the program needs to go on working belongs in `BS_DATA_DIR`.
- Up to 3000 calls a minute on each server, 32 at the same time.
- A message has up to 64 KiB. The panel keeps the last 200 for 10 minutes, and a screen gets only what comes after it opens. Keep in `kv` what must not be lost.
- The backend can also use `screen.send`.
- Calls need Linux 5.13 or newer on the server, which isolates the program.

## Control to module

| Method | Params | Result | Deadline |
|---|---|---|---|
| `init` | `{"protocol": 2, "module_id": "hello", "version": "1.0.0", "bitstream_version": "1.0.0", "settings": {}, "data_version_from": null}` | `{}` | 10 s |
| `filter` | `{"hook": "<name>", "data": {...}}` | `{"data": {...}}`, or `{"allow": bool, "reason": "..."}` for `play.authorize` | manifest `timeout_ms`, default 200 ms |
| `event` | `{"id": "1732800000000-0", "type": "line.created", "at": "2026-11-28T12:00:00Z", "module": null, "data": {...}}` | `{}` | 5 s |
| `http` | `{"method": "GET", "path": "/stats", "query": "a=1", "headers": {"content-type": "application/json"}, "body": "", "user": {"id": 1, "username": "admin", "role": "admin"}, "client": false, "ip": "203.0.113.5"}` | `{"status": 200, "headers": {"content-type": "application/json"}, "body": "{...}"}` | 10 s |
| `job` | `{"name": "tick"}`, plus `"data"` when the schedule was made with `cron.set` | `{}` | 60 s |

`data_version_from` is `null` on a fresh install, else the `data_version` the module had before (an upgrade when it is lower than the new manifest's). `http.path` is the part after `/api/v1/modules/<id>/api` (admin routes, `client: false`, `user` set) or after `/m/<id>` (client routes, `client: true`, `user: null`). `body` is the raw request or response body as a string.

## Module to control

| Method | Params | Result |
|---|---|---|
| `api` | `{"method": "GET", "path": "/streams/1", "query": "", "body": null}` | `{"status": 200, "body": <JSON>}` |
| `kv.get` | `{"key": "k"}` | `{"value": <JSON or null>}` |
| `kv.set` | `{"key": "k", "value": <JSON>}` | `{}` |
| `kv.delete` | `{"key": "k"}` | `{}` |
| `kv.list` | `{"prefix": "notes:", "after": "", "limit": 100, "keys_only": false}` | `{"items": [{"key": "notes:1", "value": <JSON>}], "next": ""}` |
| `screen.send` | `{"data": <JSON>}` | `{}` |
| `secret.get` | `{"key": "k"}` | `{"value": "text" or null}` |
| `secret.set` | `{"key": "k", "value": "text"}` | `{}` |
| `secret.delete` | `{"key": "k"}` | `{}` |
| `cron.set` | `{"name": "sync_7", "cron": "0 4 * * *", "enabled": true, "data": <JSON>}` | `{"next_run_at": "2026-12-27T04:00:00-03:00"}`, null when paused |
| `cron.list` | `{}` | `{"items": [{"name", "cron", "enabled", "data", "next_run_at", "last_run_at", "last_error"}]}` |
| `cron.delete` | `{"name": "sync_7"}` | `{"deleted": bool}` |
| `notice.set` | `{"key": "sync", "level": "warning", "title": "Sync failed", "body": null, "link": "/ext/hello", "ttl_s": 2592000}` | `{}` |
| `notice.clear` | `{"key": "sync"}` | `{"cleared": bool}` |
| `lock` | `{"name": "run", "ttl_s": 60}` | `{"ok": bool}` |
| `unlock` | `{"name": "run"}` | `{"ok": bool}` |
| `panel` | `{}` | `{"timezone": "America/Sao_Paulo", "bitstream_version": "1.0.0", "importing": false}` |
| `log` (notification, no id) | `{"level": "info", "msg": "text", "stream_id": 101}` | none |

`log` writes in the module log. With `stream_id` (optional) and the permission `streams:write`, the line goes to the log of that channel instead, with the name of the module before the text. At most 10 such lines per second. A line that cannot go there (no permission, no such channel, over the limit) goes to the module log. On a server, `stream_id` must be a channel of that server, and the other lines go to the log of bs-node.

`api` runs the admin API (`spec/openapi/admin.yaml`, path relative to `/api/v1`) as the module's own API key: the scopes in `permissions`, 600 requests per minute, audited, never allowed to do what needs a signed in person (2FA, passwords, API keys, modules). KV: keys up to 200 characters, values up to 4 MiB, 100 000 keys per module (10 000 before Bitstream 0.9.0).

`kv.list` gives the keys in order, up to 1000 at a time. From Bitstream 0.9.0, `next` is empty on the last page: otherwise send it as `after`, with the same `prefix`, to get the next one. With `limit` (1 to 1000), or from a server, a page also ends near 8 MiB, so it can have fewer items than `limit`. `keys_only` leaves the values out.

`cron.*` (from Bitstream 0.7.0) makes schedules while the module runs, for example one per account. `cron.set` creates the schedule, or replaces all of it when the name exists: `enabled` is true and `data` is null when left out. `"enabled": false` pauses it. At each matching minute, in the panel timezone, the module gets `job` with its `name` and `data`. Names have 1 to 32 characters of `a-z`, `0-9` and `_` and cannot repeat a job of the manifest. Up to 100 schedules per module and 64 KiB of `data` each. Schedules survive restarts and updates. Nothing runs while the module is off, and missed runs are not made up. An older panel answers `-32601`.

`notice.*` (from Bitstream 0.7.0) shows a notice to the admins, in the bell and on the Alerts page. `notice.set` creates it, or replaces it when the `key` exists. `level` is `info` (default), `warning` or `critical`. `title` (up to 200 characters) and `body` (up to 1000) are a text, or texts by language with `en`: `{"en": "Sync failed", "pt-BR": "A sincronização falhou"}`. `link` is a page of the panel and starts with `/`. It ends by itself after `ttl_s` (60 to 7 776 000, default 30 days) and leaves the screen while the module is off. Setting the same notice again does not mark it as unread. An admin can remove it: a later `notice.set` shows it again. Up to 50 per module.

`secret.*` keeps values up to 256 KiB encrypted in the panel database: use it for passwords and for addresses that hold one. `lock` takes a lock shared by every process of the module (a panel may run on several machines). The holder renews it by asking again, and it ends by itself after `ttl_s` (1 to 3600). `importing` says a list import of the panel is running.

## Catalog calls (permission `catalog:sync`)

For modules that keep channels, movies and series in the panel. A module only changes and removes items it created. Each item has an `external_id` (1 to 512 characters) chosen by the module and unique per kind. `prefix` selects the items whose `external_id` starts with it. Item kinds are `live`, `radio`, `movie`, `series` and `episode`; where a call says `stream` it means live channels and radios.

| Method | Params | Result |
|---|---|---|
| `catalog.categories` | `{"prefix": "1:", "bouquet_ids": [1]}` | `{"items": [{"id", "kind", "name", "is_adult", "holds", "usable"}]}`. `holds`: it has items of the prefix. `usable`: every item in it is of the prefix or in the bouquets. |
| `catalog.category` | `{"kind": "movie", "name": "Action", "is_adult": false}` | `{"id": 9}`, a new category |
| `catalog.list` | `{"kind": "stream", "prefix": "1:", "after": 0, "limit": 5000}` | `{"items": [{"kind", "id", "external_id", "parent", "name", "category_id", "placed", "urls", "created_at"}], "next": 0}`. `next` goes in `after`, 0 is the end. `parent` is the series of an episode. `placed` is the category the module last chose, null when unknown. |
| `catalog.urls` | `{"bouquet_ids": [1], "after": ""}` | `{"urls": [...], "next": ""}`: the source URLs of everything in the bouquets |
| `catalog.apply` | `{"items": [...]}`, up to 500 | `{"items": [{"external_id", "id", "action"}]}`. `action`: `created`, `moved`, `none`, `invalid` |
| `catalog.rewrite` | `{"prefix": "1:"}` or `{"items": [{"kind", "id"}]}`, plus `"from"` and `"to"` | `{"changed": 3}`: text replaced in source URLs |
| `catalog.remove` | `{"items": [{"kind", "id"}]}`, up to 500 | `{"removed": 3}`. A series that still has episodes stays. |
| `catalog.usage` | `{"prefix": "1:"}` | `{"items": [{"kind", "id", "now", "day"}]}`: source connections held now and sessions in the last 24 h, without who watched |

An item of `catalog.apply` has `kind`, `external_id`, `name`, `category_id` (0 for none), `urls`, `logo`, `bouquet_ids`, `node_ids` and `account_id`, plus by kind: channels `mode`, `tvg_id`, `user_agent`, `referrer`; movies `year`, `rating`, `direct_source`; series `year`, `rating`, `plot`, `cast`, `director`, `genre`, `release_date`, `backdrops`, `trailer`, `run_min`; episodes `parent_id` or `parent` (the `external_id` of the series), `season`, `episode`, `plot`, `release_date`, `rating`, `duration_s`, `direct_source`. An item that exists is left as it is, unless `"move": true`, which puts it in `category_id`.

A module with this permission gets 90 s to answer its admin routes, and they need an admin who may change channels, movies and series. An `audit` text in the `http` result of an admin route is written to the audit log.

## Filters

Chained in module id order: each module gets the previous module's output. A module that fails or misses the deadline is skipped (fail-open), unless its manifest says `"fail_closed": true`, then the request fails (`play.authorize`: denied).

| Hook | Data | Schema |
|---|---|---|
| `playlist` | `{"line": {"id", "username"}, "type": "m3u" or "m3u_plus", "entries": [{"kind", "id", "name", "tvg_id", "logo", "group", "url"}]}`. `kind`: live, radio, created, movie, episode. `url` holds `{username}` and `{password}` placeholders; modules never see line passwords. Return the entries to write (filter, rename, reorder, add). | `filter-playlist.schema.json` |
| `player_api` | `{"line": {"id", "username"}, "action": "login" or the get_* action, "body": <the JSON response>}`. Return the new `body`. | `filter-player_api.schema.json` |
| `play.authorize` | `{"line": {"id", "username"}, "kind": "live" or "radio" or "movie" or "episode", "content_id", "ip", "user_agent", "country", "asn"}`. Return `{"allow", "reason"}`; the first deny wins and the viewer gets 403 with the reason. | `filter-play.authorize.schema.json` |
| `stream.source` | `{"stream_id", "name", "kind": "live" or "radio" or "created", "url", "user_agent", "headers", "variant", "audio_variant"}`. Return the fields to change, including `input_args` (extra FFmpeg input options); a field left out stays as it was. The node adds the options before `-i` and selects the chosen video and audio (`variant`, `audio_variant`, where `none` means no sound). FFmpeg reads a DASH source through the node, which downloads each segment whole and tries again on errors. It opens the address directly when `input_args` has network options (`-http_proxy`, `-headers`, `-cookies`, `-user_agent`, `-referer`) or when the node cannot read the manifest. To keep the node in the path, return `user_agent` and `headers` instead. | `filter-stream.source.schema.json` |
| `stream.url` | `{"stream_id", "source_id", "name", "kind": "live" or "radio", "position", "node_id", "url", "error", "reason", "attempt"}`. Return `{"url": "https://..."}`, or `{"url": null}` when there is none. See below. | `filter-stream.url.schema.json` |

### stream.url: a new URL for a source that failed

From Bitstream 0.7.0, permission `streams:write`. An older panel refuses to install a module that declares it. This filter is not chained: the panel calls only the module chosen in the source (`url_module`), and only while the source has it turned on (`url_module_on`).

1. The source does not open, or stops while on air. The channel waits for the module.
2. The module returns a URL. The panel saves it in the source, in place of the old one, and the server opens it. If it fails within 10 seconds, the channel goes to the next source. If it plays longer and fails later, the module is asked again.
3. No URL, an error, a timeout or a module that is off: the channel goes to the next source.

- `timeout_ms`: default 10 000, maximum 60 000. `fail_closed` has no effect. Other calls of the module arrive while it works on this one, and many sources can fail together: answer calls in parallel.
- `url` is the saved URL that failed. `error` is a text without credentials. `reason` is a code: `no_data`, `frozen`, `ended`, `refused`, `timeout`, `not_found`, `forbidden`, `http_error`, `dns`, `not_ts` or `unavailable`. `attempt` counts the calls since the source last played for 10 seconds.
- `{"url": null}` is a normal answer, not an error of the module. A URL that the panel refuses in the channel form is an error. Errors and timeouts of this filter show in the health of the module, but they do not count for the automatic shutdown: the hook runs when a provider is failing.
- While the channel plays from a later source, the module is asked for the better one at most every 5 minutes. With warm backup, the backup goes on air at once and the module is asked in the background.
- The source needs a server with bs-node 0.7.0 or later. Channels in direct mode and 24/7 channels do not call the filter.

`PATCH /streams/sources` of the admin API (`api` call) sets `url_module`, `url_module_on` and `url` on up to 1000 sources at once. Source ids change when an admin saves the channel: keep the stream id too.

## Events

At-least-once: the same event can arrive twice after a crash; use `id` to dedupe. The data of each type is in `event-<type>.schema.json`. `module` is the id of the module whose `api` call caused the event, else null: a module that changes lines on `line.updated` checks it to not answer itself.

A module needs the permission of an event to declare it. The first three are older than this rule. The rest came with Bitstream 0.7.0: an older panel refuses to install a module that declares one.

| Type | Permission | Data |
|---|---|---|
| `line.created` | none | line fields |
| `stream.failed` | none | `{"stream_id", "node_id", "state": "error", "reason", "error"}` |
| `stream.failover` | none | `{"stream_id", "node_id", "state": "fallback", "source_index", "reason"}` |
| `line.renewed` | `lines:read` | line fields plus `{"periods", "credits_charged"}` |
| `line.updated` | `lines:read` | line fields plus `{"fields"}` |
| `line.enabled` | `lines:read` | line fields |
| `line.disabled` | `lines:read` | line fields plus `{"reason"}` |
| `line.banned` | `lines:read` | line fields |
| `line.unbanned` | `lines:read` | line fields |
| `line.deleted` | `lines:read` | `{"line_id", "username"}` |
| `line.expiring` | `lines:read` | line fields plus `{"days"}` |
| `line.expired` | `lines:read` | line fields |
| `connection.started` | `connections:read` | `{"session_id", "line_id", "kind", "content_id", "node_id", "ip", "user_agent"}` |
| `connection.ended` | `connections:read` | `{"session_id", "line_id", "kind", "content_id", "node_id", "ip", "user_agent", "reason", "seconds", "bytes"}` |
| `connection.limit` | `connections:read` | `{"line_id", "username", "max_connections", "kind", "content_id", "ip", "user_agent"}` |
| `stream.recovered` | `streams:read` | `{"stream_id", "node_id", "source_index"}` |
| `node.offline` | `nodes:read` | `{"node_id", "name", "last_seen_at"}` |
| `node.online` | `nodes:read` | `{"node_id", "name"}` |
| `ticket.created` | `tickets:read` | `{"ticket_id", "user_id", "username", "subject", "priority"}` |
| `ticket.replied` | `tickets:read` | `{"ticket_id", "user_id", "subject", "author_id", "from_staff"}` |
| `user.credits` | `users:read` | `{"user_id", "amount", "balance", "actor_id", "note"}` |
| `movie.created` | `vod:read` | `{"movie_id", "name"}` |
| `series.created` | `vod:read` | `{"series_id", "name"}` |
| `episode.created` | `vod:read` | `{"episode_id", "series_id", "season", "episode", "title"}` |
| `import.done` | `vod:read` | `{"import_id", "created", "updated", "sources_added"}` |
| `backup.done` | `backups:read` | `{"backup_id", "filename", "size_bytes"}` |
| `backup.failed` | `backups:read` | `{"backup_id", "filename", "error"}` |

Line fields: `line_id`, `username`, `owner_id`, `package_id`, `exp_date`, `max_connections`, `trial`.

- `line.updated`: `fields` has the names of the changed fields. An admin who types a new date sends this one, not `line.renewed`. A save that turns the line on or off also sends `line.enabled` or `line.disabled`.
- `line.disabled`: `reason` is `manual`, `detection` or `expired`.
- `line.expiring`: sent 7, 3 and 1 days before the end (`days`). Not sent for lines created with less time than that. `line.expired`: sent when the time ends. Both only for lines that are on, once each, checked every minute. A panel that was off tells the last 24 hours when it comes back.
- `connection.started` and `connection.ended`: viewers of the servers. Content that the app opens directly at the source has none. A viewer who opens too slowly may have only the end. `kind` is `live`, `radio`, `movie` or `episode`.
- `connection.limit`: a line with all its connections in use opened one more. The new viewer was refused, or the oldest one was cut, as the line is set. At most once a minute per line.
- `stream.recovered`: a channel that failed plays again, also when it plays from a backup source.
- `node.offline`: a server is offline for a minute or more. `node.online`: a server told as offline is back.
- `movie.created`, `series.created`, `episode.created`: made one by one. A list import sends one `import.done`.

## Frontend

`ui.entry` is one ES module. It must not bundle Vue: use `window.bitstream.vue`. It calls `window.bitstream.register("<id>", (sdk) => {...})`. The SDK (`web/src/modules/sdk.ts`) is documented in `docs/reference/modules.md`.
