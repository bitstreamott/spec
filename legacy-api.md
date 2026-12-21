# Legacy API (XUI compatible)

The legacy API lets software written for the XUI.one admin API, such as billing panels, work with Bitstream
without changes. It accepts the same URLs, parameters and actions and answers with the same envelopes, column names and
value formats. It covers the actions these clients use in practice, not the whole XUI API.

New integrations should use the native admin API (`openapi/admin.yaml`).

## Turning it on

1. In the panel, open Security, API keys and create a key of the kind "Legacy (XUI)". Pick its permissions,
   and optionally its allowed IPs and an expiry date. The key is shown once.
2. The first legacy key turns the legacy API on. Each legacy key gets its own access code (`access_code` on the key).
   Its URL is one of the hosts from `GET /api/v1/legacy-api` plus that code: `https://<panel host>/<access code>/`.
3. Give the client that URL and the key, as you would for XUI.

Each access code is separate from the panel access code, and a key works only under its own code. You can give one key
a new code (`POST /api/v1/api-keys/{id}/rotate-code`): its old URL stops at once and the other keys are not touched.
An admin can also turn the whole legacy API off (`PATCH /api/v1/legacy-api`). While it is off, every legacy URL answers
like any unknown path.

## Requests

```
GET  https://<panel host>/<access code>/?api_key=<key>&action=<action>&<parameters>
POST https://<panel host>/<access code>/   (form body, same parameters)
```

- The paths `/<code>/`, `/<code>/index.php` and `/<code>/api.php` are accepted.
- Query string and form body (urlencoded or multipart) are merged. The body wins when a name is in both.
- Lists use PHP brackets: `access_output[]=1&access_output[]=2` or `access_output[0]=1&access_output[1]=2`.
  `bouquets_selected` is a JSON array in one parameter: `[1,2]` or `["3","6"]`.
- Table parameters keep their names: `start`, `limit` (0 or missing means 50), `order[0][dir]`, `search[value]`.
- Dates (`exp_date`) are accepted as `2026-11-29T23:59:00`, `2026-11-29 23:59`, `29-11-2026 23:59`, RFC 3339 with a zone,
  or unix seconds. Dates without a zone are read in the panel timezone (Settings, General). An empty date, `0` or
  `no_expire` means the line never expires.

## Answers

Every answer is HTTP 200 with a JSON body.

| Case | Body |
|---|---|
| Success | `{"status":"STATUS_SUCCESS"}`, with `"data"` when there is a row |
| Not found, or not yours | `{"status":"STATUS_FAILURE"}` |
| Bad, revoked or expired key, IP not allowed | `{"status":"STATUS_FAILURE","error":"Invalid API key."}` |
| Unknown action | `{"status":"STATUS_FAILURE","error":"Invalid action."}` |
| Permission missing on the key | `{"status":"STATUS_NO_PERMISSIONS"}` |
| Refused input | `{"status":"STATUS_<CODE>","error":"<reason>"}` |
| Table lists | `{"status":"STATUS_SUCCESS","data":[...],"recordsTotal":N,"recordsFiltered":M}` (M is min(N, limit)) |
| "Get all" lists | a plain JSON array, no envelope |

Status codes used for refused input: `STATUS_EXISTS_USERNAME`, `STATUS_INVALID_DATE`, `STATUS_INVALID_INPUT`,
`STATUS_INVALID_PASSWORD`, `STATUS_INVALID_EMAIL`, `STATUS_INVALID_USERNAME`, `STATUS_INVALID_PACKAGE`,
`STATUS_INSUFFICIENT_CREDITS`. The `error` field explains the reason in English.

Rows use XUI column names. Every value is a string, `null` stays null, dates are unix seconds, and JSON columns
(`bouquet`, `allowed_outputs`, `groups`) are JSON text. Ids are Bitstream ids: `lines.id`, user ids (`member_id`,
`owner_id`), package, bouquet and channel ids are the panel's own.

Output formats use XUI ids: 1 is HLS (m3u8), 2 is MPEG-TS. 3 (RTMP) is not offered and is ignored.

## Security

- A legacy key is 32 letters and digits. It is stored only as a hash and works only on the legacy URL. Native
  `bsk_` keys do not work there, and legacy keys do not work on `/api/v1`.
- A key acts as its owner. It never does more than its permissions allow, and never more than the owner's group allows.
  A reseller's key sees only that reseller and its sub-resellers.
- Allowed IPs, expiry and revocation are checked on every call. A refused IP answers "Invalid API key.".
- Each key may make 600 calls per minute. An IP that sends 20 invalid keys is refused for 15 minutes.
- Every change is written to the audit log with the key that made it.
- Answers never contain password hashes or API keys. `user_info` shows the caller's own key masked.

## Permissions

| Permission | Actions | Who may grant it |
|---|---|---|
| `legacy:lines:read` | get_line, get_lines | admins, resellers |
| `legacy:lines:write` | create_line, edit_line, delete_line, enable_line, disable_line, ban_line and unban_line (ban for admin keys) | admins, resellers |
| `legacy:users:read` | get_user, get_users, get_groups, get_group, user_logs | admins, resellers |
| `legacy:users:write` | create_user, edit_user, enable_user, disable_user, delete_user, adjust_credits | admins, resellers |
| `legacy:catalog:read` | get_packages, get_package, packages, get_bouquets, get_bouquet, get_categories, get_category, get_servers; get_streams and get_server_stats for admin keys | admins, resellers |
| `legacy:streams:control` | start_stream, stop_stream | admins |
| `legacy:connections:read` | live_connections, activity_logs | admins, resellers |
| `legacy:connections:kill` | kill_connection | admins, resellers |
| `legacy:epg:reload` | reload_epg | admins |
| `legacy:logs:read` | login_logs, credit_logs, get_blocked_ips | admins |
| `legacy:postgresql_query` | mysql_query | the owner, or a role with roles:delegate |

`user_info` needs no permission. Each permission also needs the matching native permissions on the owner's group
(listed by `GET /api/v1/legacy-api`).

## Actions

### Lines

| Action | Parameters | Answer |
|---|---|---|
| `get_line` | `id` | `data`: the line |
| `get_lines` | `start`, `limit`, `search[value]`, `reseller` (owner id), `filter` (1 active, 2 disabled, 3 banned, 4 expired, 5 trial, 6 restreamer, 8 expiring within 14 days), `order[0][dir]` | table |
| `create_line` | `username`, `password` (random when missing), `member_id` (owner, a reseller you manage), `package_id`, `max_connections`, `exp_date`, `bouquets_selected`, `access_output[]`, `enabled`, `admin_enabled`, `is_trial`, `is_restreamer`, `admin_notes`, `reseller_notes`, `allowed_ips[]`, `allowed_ua[]`, `forced_country` | `data`: the new line |
| `edit_line` | `id` plus any field of `create_line` | `data`: the line |
| `delete_line`, `enable_line`, `disable_line`, `ban_line`, `unban_line` | `id` | status only |

Line columns: `id, member_id, username, password, last_ip, exp_date, admin_enabled, enabled, admin_notes,
reseller_notes, bouquet, allowed_outputs, max_connections, is_restreamer, is_trial, is_mag, is_e2, is_stalker,
is_isplock, allowed_ips, allowed_ua, created_at, pair_id, force_server_id, as_number, isp_desc, forced_country,
bypass_ua, play_token, last_expiration_video, package_id, access_token, contact, last_activity, last_activity_array,
updated`. `admin_enabled` 0 means banned. For reseller keys `admin_notes` and `last_ip` are empty.

Rules that differ from XUI:

- `edit_line` changes only the fields sent. Fields left out keep their value.
- Admin keys create lines for free, as in XUI. Reseller keys pay the package price like a sale in the panel, need
  `package_id`, and cannot set `exp_date`, `admin_notes` or `is_restreamer`: the package decides.
- Reseller keys renew a line with `edit_line` and `package_id` (or `package`, as XUI's reseller API sends it): one
  period of the package is added from the later of `exp_date` and now, and its price is charged, as in XUI. Without
  enough credits nothing changes and the answer is `STATUS_INSUFFICIENT_CREDITS`. `trial=1` is accepted like `is_trial`.
- Trials per day follow the group's `max_trials_per_day`. 0 is no limit; a trial exists only on packages with trials on.
- `is_trial` on an admin key without a package only marks the line as a trial.
- `force_server_id`, `isp_clear` and device fields are ignored.

### Resellers and credits

| Action | Parameters | Answer |
|---|---|---|
| `user_info` | none | `data`: the key owner, `permissions`: its group (`advanced` lists the key's legacy permissions) |
| `get_user` | `id` | `data`: the user |
| `get_groups` | none | bare list of user groups (`group_id`, `group_name`, `is_admin`, `is_reseller`, ...). A reseller sees only its own group. |
| `get_group` | `id` | `data`: the group |
| `get_users` | `start`, `limit`, `search[value]`, `filter` (-1 on, -2 off, or a group id), `reseller` (owner id), `order[0][column]`, `order[0][dir]` | table: `member_group_id, id, status, notes, owner_id, credits, username, email, ip, date_registered, last_login, owner_username, is_reseller, user_lines, mag_lines, e2_lines, user_count, group_name`. A reseller key sees its own tree. |
| `enable_user`, `disable_user`, `delete_user` | `id` (a reseller you manage, never an admin account) | status only. `delete_user` gives the balance back to the parent and is refused while the reseller has lines. |
| `user_logs` | `start`, `limit`, `search[value]`, `range` (`2026-12-01 - 2026-12-21`), `reseller`, `filter` (new, extend, edit, enable, disable, delete, adjust_credits), `order[0][column]`, `order[0][dir]` | table: `id, owner, owner_url, line_label, line_url, text, cost, credits_after, date`. What resellers did, with the credits it cost. |
| `create_user` | `username`, `password` (at least 10 characters, random when missing), `email`, `member_group_id`, `owner_id`, `status`, `notes`, `credits` | `data`: the new user |
| `edit_user` | `id`, `username`, `email`, `status`, `notes`, `credits`, `password` | `data`: the user |
| `adjust_credits` | `id`, `credits` (added, negative takes away), `reason` | status only |

User columns: `id, username, email, ip, date_registered, last_login, member_group_id, credits, notes, status,
reseller_dns, owner_id, override_packages, hue, theme, timezone, api_key, lang`. There is no `password` column and
`api_key` is always empty.

- `create_user` creates resellers only. `member_group_id` is used when it is a reseller group of this panel, otherwise
  the "Resellers" group. `owner_id` becomes the parent when it is a reseller.
- In `edit_user`, `credits` is the new balance. The difference is written to the credit ledger. A reseller key moves
  the credits from its own balance. `member_group_id` and `owner_id` are not changed by `edit_user`.
- Credits are whole units. Decimal values are rounded to the nearest unit.
- A password cannot be changed with a key, as in the native API.

### Catalog

| Action | Parameters | Answer |
|---|---|---|
| `get_packages` | none | array: `id, package_name, is_addon, is_trial, is_official, trial_credits, official_credits, trial_duration, trial_duration_in, official_duration, official_duration_in, groups, bouquets, addon_packages, is_line, is_mag, is_e2, is_restreamer, is_isplock, output_formats, max_connections, force_server_id, forced_country, lock_device, check_compatible`. Reseller keys see the packages their group sells. |
| `get_package` | `id` | `data`: the package |
| `packages` | none | `data`: the packages that sell a subscription or give a trial (XUI's reseller API name) |
| `get_bouquet` | `id` | `data`: the bouquet |
| `get_category` | `id` | `data`: the category, of any type |
| `get_servers` | none | array of servers online in XUI's `servers` layout (`id, server_name, domain_name, server_ip, http_broadcast_port, https_broadcast_port, total_clients, status, network_guaranteed_speed, watchdog_data, connections, users, server_online, ...`). Reseller keys see `Server #id` as the name. |
| `get_server_stats` | `server_id` (the first server online when missing) | `data`: `cpu, cpu_cores, cpu_avg, cpu_name, total_mem, total_mem_free, total_mem_used (KB), total_mem_used_percent, total_disk_space, free_disk_space, kernel, uptime, total_running_streams, bytes_sent, bytes_received (per second), network_speed, open_connections, total_connections, online_users, total_users, total_streams, offline_streams, network_guaranteed_speed, ...`. Admin keys. |
| `get_bouquets` | none | array: `id, bouquet_name, bouquet_channels, bouquet_movies, bouquet_radios, bouquet_series, bouquet_order` |
| `get_categories` | none | array of live categories: `id, category_type, category_name, parent_id, cat_order, is_adult` |
| `get_streams` | `start`, `limit`, `search[value]`, `category`, `stream_id`, `server` | table, one row per channel: `id, stream_id, type, stream_icon, stream_display_name, server_id, server_name, stream_status (0 running, 1 not running), stream_started, bitrate, clients, on_demand, category_id, epg_id, channel_id, ...` |

### Channels, EPG and connections

| Action | Parameters | Answer |
|---|---|---|
| `start_stream`, `stop_stream` | `id`, `server_id` | status only. `server_id` is used when it is one of the channel's servers; otherwise all of them. |
| `reload_epg` | `id` or `epg_id` (all enabled sources when missing) | status only |
| `live_connections` | `start`, `limit`, `user_id` (line), `stream_id`, `server_id`, `order[0][dir]` | table: `user_id, stream_id, server_id, user_agent, user_ip, container, date_start, geoip_country_code, isp, uuid, activity_id, active_time, server_name, stream_display_name, type, username, ...` |
| `kill_connection` | `activity_id` (or `uuid`) from `live_connections` | status only |
| `activity_logs` | `start`, `limit`, `search[value]`, `range`, `user_id` (line), `stream_id`, `server_id`, `order[0][column]`, `order[0][dir]` | table of finished sessions: `activity_id, user_label, user_sub, user_url, stream_name, stream_url, server_name, server_url, proxy_via, player, isp, user_ip, country, date_start, date_end, duration, container, is_restreamer`. A reseller key sees its own lines. |

### Logs

| Action | Parameters | Answer |
|---|---|---|
| `login_logs` | `start`, `limit`, `search[value]`, `order[0][dir]` | table: `id, type, access_code, code, user_id, username, status, login_ip, date` |
| `credit_logs` | `start`, `limit`, `search[value]`, `range`, `reseller` (target or giver id), `order[0][column]`, `order[0][dir]` | table: `id, admin_id, owner_username, owner_url, target_id, target_username, target_url, amount, reason, date`. Credits given by an admin or moved to a sub reseller. |
| `get_blocked_ips` | none | array: `id, ip, notes, date` |

### mysql_query

XUI runs any SQL sent in `query`. Bitstream never runs the SQL it receives. It accepts these forms on XUI's `lines` and
`users` columns and runs them as safe queries on its own tables:

```
SELECT * | col[, col...] FROM lines|users WHERE cond [AND cond...] [ORDER BY col [ASC|DESC]] [LIMIT n]
UPDATE lines SET col = value[, col = value...] WHERE id = n | id IN (n[, n...])
```

- `cond` is `col = value` or `col IN (value, ...)`. Names may use backticks. Strings use single or double quotes with
  MySQL escapes.
- Columns in conditions and ORDER BY: lines `id, member_id, username, exp_date, admin_enabled, enabled, admin_notes,
  reseller_notes, max_connections, is_restreamer, is_trial, is_mag, is_e2, is_stalker, is_isplock, package_id,
  created_at, last_activity`; users `id, username, email, member_group_id, credits, notes, status, owner_id,
  date_registered, last_login`.
- UPDATE may set `enabled`, `admin_enabled`, `max_connections`, `exp_date` (unix seconds, 0 or NULL for never),
  `admin_notes` and `reseller_notes`. Each line is changed like an edit in the panel.
- A SELECT returns at most 10000 rows. Results are limited to what the key may see.
- Anything else (other tables or columns, OR, other operators, functions, subqueries, joins, comments, more than one
  statement) answers `{"status":"STATUS_FAILURE","error":"Query not supported by the legacy API."}`.

Answer: `{"status":"STATUS_SUCCESS","data":[rows],"insert_id":0}`. An UPDATE returns `"data":[]`.

Examples that work:

```
SELECT * FROM `lines` WHERE username = 'client01'
SELECT * FROM `users` WHERE username = 'reseller01'
SELECT id, enabled FROM `lines` WHERE id IN (101,102)
UPDATE `lines` SET enabled=0 WHERE id IN (101,102)
```
