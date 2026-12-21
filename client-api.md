# Bitstream client API (Xtream compatible)

This is the contract for the API that IPTV apps (TiviMate, IPTV Smarters, XCIPTV, OTT Navigator, Kodi PVR IPTV Simple, VLC and others) use. It is served by `bs-control` on the client port (8080 in development, 80/443 in production) at the root path, not under `/api/v1`.

Real apps parse these responses with little tolerance, so the JSON field names, field order and **JSON types** below are the contract. Where existing Xtream servers behaved inconsistently, this document picks one behaviour and says so (look for "Decision").


## 0. General rules

- Methods: `GET` and `POST` on `player_api.php`, `get.php`, `xmltv.php`, `/playlist/...` and `/epg/...` (form or query parameters are merged; `player_api.php` also accepts a JSON body when `username` is not in the query, and JSON numbers are read as written, so `"vod_id":1000000` works). `HEAD` is answered on stream URLs (section 4) and on playlists and guides (headers only, same status as `GET`). Other methods get `405`.
- Encoding: UTF-8. JSON is compact (`encoding/json` style). Decision: we do not escape `/` as `\/` nor non ASCII as `\uXXXX`; both forms are equivalent JSON and every app we target parses them.
- CORS: `Access-Control-Allow-Origin: *` on every client endpoint (no credentials mode). `OPTIONS` preflight on client paths (`player_api.php`, `get.php`, `xmltv.php`, `panel_api.php`, `/live`, `/movie`, `/series`, `/timeshift`, `/streaming`, `/playlist`, `/epg`, short URLs) answers `204` with `Access-Control-Allow-Methods: GET, POST, HEAD, OPTIONS`, `Access-Control-Allow-Headers: Content-Type, Range, Accept, ...`, `Access-Control-Max-Age: 86400`, and no `Allow-Credentials`. The admin API (`/api/v1`) keeps its own strict CORS.
- Credentials: a line logs in with `username` and `password` exactly as stored (case sensitive). There is no `token`, access token or activation code login in v1.
- Real client IP: taken from `X-Forwarded-For` / `CF-Connecting-IP` only when the direct peer is in `settings.client_api.trusted_proxies`.
- Rate limits: per IP, about 20 requests per second with a small burst on API endpoints. Repeated failed logins from one IP (`settings.client_api.max_failed_logins_per_ip` per 10 minutes) block that IP for 15 minutes (`blocked_ips` with `source=auto`).
- Access logs redact the username and password in paths and queries.
- Unix timestamps are seconds. Formatted dates use `YYYY-MM-DD HH:MM:SS` in the panel timezone (`settings.general.timezone`).

### Base URL

`{base}` below is `settings.general.client_url` (falls back to `panel_url`), with a trailing slash, for example `http://tv.example.com/`. The port is written only when it is not the scheme default (80 for http, 443 for https), for example `http://tv.example.com:8080/`; `server_info.port` and `https_port` always carry it. Decision: we never build URLs from the request `Host` header (that allowed host header injection into playlists).

### Which lines may use the API

A line is **valid** when `banned = false`, `enabled = true` and `exp_date` is null or in the future. On top of that, the request must pass the restrictions below, in this order:

1. Global blocks: IP or range in `blocked_ips`, country in `blocked_countries`, ASN in `blocked_asns`, user agent in `blocked_user_agents`.
2. Line restrictions: `allowed_ips` (if not empty), `allowed_user_agents` (if not empty, exact match), `forced_country` (GeoLite2 country of the client IP).
3. For stream URLs only: output allowed (`allowed_outputs`), content in one of the line's bouquets, connection slot available (section 4.4).

## 1. player_api.php

Paths: `/player_api.php`, `/player_api`, and `/player_api/{username}/{password}` (login in the path, as XUI stream providers call it). Parameters: `username`, `password`, `action` and action specific parameters.

### 1.1 Authentication errors

Always **HTTP 200** with `Content-Type: application/json; charset=utf-8`. Apps read `user_info.auth`.

```json
{"user_info":{"auth":0,"status":"Expired","message":"Account has expired."}}
```

| Case | `status` | `message` |
|---|---|---|
| Missing username or password | (absent) | `No credentials provided.` |
| Unknown username or wrong password | (absent) | `Username or password is invalid.` |
| `banned = true` | `Banned` | `Account has been banned.` |
| `enabled = false` | `Disabled` | `Account has been disabled.` |
| Expired | `Expired` | `Account has expired.` |
| A restriction failed (IP, user agent, country, ASN, blocked IP) | `Disabled` | `Access denied by line restrictions.` |
| `settings.general.maintenance_mode` | `Maintenance` | `settings.general.maintenance_message` |

`auth` is the integer `0`. When `status` or `message` is absent, the key is not present at all. Only invalid credentials count towards the brute force limit.

### 1.2 Actions

`action` can be the name or the legacy numeric code. Unknown actions behave like no action.

| Name | Code | Extra parameters | Response |
|---|---|---|---|
| (none) | | | login object (1.3) |
| `get_live_categories` | 201 | | array of Category |
| `get_vod_categories` | 200 | | array of Category |
| `get_series_categories` | 206 | | array of Category |
| `get_live_streams` | 202 | `category_id`, `params[offset]`, `params[items_per_page]` | array of LiveStream |
| `get_vod_streams` | 203 | `category_id`, `params[offset]`, `params[items_per_page]` | array of VodStream |
| `get_vod_info` | 209 | `vod_id` | VodInfo |
| `get_series` | 208 | `category_id` | array of Series |
| `get_series_info` | 204 | `series_id` | SeriesInfo |
| `get_short_epg` | 205 | `stream_id`, `limit` (default 4) | `{"epg_listings":[...]}` |
| `get_simple_data_table` | 207 | `stream_id` | `{"epg_listings":[...]}` |
| `get_epg` | 0 | `stream_id`, `from_now` | array of EpgRaw |

All successful responses are HTTP 200 JSON. An empty result is `[]` (or the empty shapes noted per action), never an error.

Content visibility: a line sees exactly the items in its bouquets, in bouquet order (`line_bouquets.position`, then the position inside each bouquet), with duplicates across bouquets removed (first occurrence wins). Disabled content is hidden.

### 1.3 Login (no action)

Field order as listed. Types are exact.

```json
{
  "user_info": {
    "username": "joao2291",
    "password": "k8Jw2pQz",
    "message": "",
    "auth": 1,
    "status": "Active",
    "exp_date": "1798761600",
    "is_trial": "0",
    "active_cons": "0",
    "created_at": "1764331200",
    "max_connections": "1",
    "allowed_output_formats": ["m3u8", "ts"]
  },
  "server_info": {
    "panel": "Bitstream OTT",
    "version": "0.4.0",
    "url": "tv.example.com",
    "port": "80",
    "https_port": "443",
    "server_protocol": "http",
    "rtmp_port": "8880",
    "timestamp_now": 1795876200,
    "time_now": "2026-11-28 14:30:00",
    "timezone": "America/Sao_Paulo",
    "process": true
  }
}
```

| Field | JSON type | Value |
|---|---|---|
| `user_info.username` | string | line username |
| `user_info.password` | string | line password (decrypted) |
| `user_info.message` | string | `settings.general.message_of_day`, `""` when unset |
| `user_info.auth` | integer | `1` |
| `user_info.status` | string | `"Active"` (other states never reach this response) |
| `user_info.exp_date` | string or null | Unix seconds as a decimal string; JSON `null` when the line never expires |
| `user_info.is_trial` | string | `"0"` or `"1"` |
| `user_info.active_cons` | string | open connections of the line (pending and active slots), e.g. `"0"` |
| `user_info.created_at` | string | Unix seconds as a string |
| `user_info.max_connections` | string | e.g. `"1"` |
| `user_info.allowed_output_formats` | array of string | the line `allowed_outputs` mapped to `"m3u8"`, `"ts"` and `"mpd"`, in that order. `mpd` only when the line allows DASH; each channel must also have DASH output on. Decision: never reports `"rtmp"` (not supported) and never reports formats the stream URLs would refuse. |
| `server_info.panel` | string | always `"Bitstream OTT"` |
| `server_info.version` | string | Bitstream version without the leading `v`, e.g. `"0.4.0"` |
| `server_info.url` | string | host part of `client_url`, no scheme, no port |
| `server_info.port` | string | HTTP port of `client_url` (`"80"` by default) |
| `server_info.https_port` | string | HTTPS port (`"443"` by default) |
| `server_info.server_protocol` | string | `"https"` when the request arrived over TLS, else `"http"` |
| `server_info.rtmp_port` | string | always `"8880"` (placeholder kept because some apps expect the key) |
| `server_info.timestamp_now` | integer | current Unix time |
| `server_info.time_now` | string | current time, `YYYY-MM-DD HH:MM:SS`, panel timezone |
| `server_info.timezone` | string | IANA name of the panel timezone |
| `server_info.process` | boolean | `true` |

`panel_api.php` is not served in v1 (it dumped the whole catalogue in one response). It answers `{"user_info":{"auth":0,"status":"Disabled","message":"Legacy panel_api access has been disabled."}}`.

### 1.4 Category

```json
{"category_id": "4", "category_name": "Sports", "parent_id": 0}
```

| Field | Type | Value |
|---|---|---|
| `category_id` | string | category id |
| `category_name` | string | name |
| `parent_id` | integer | always `0` |

Only categories that contain at least one item visible to the line are listed, ordered by `categories.position`. `get_live_categories` lists `live` categories followed by `radio` categories. Items without a category are listed under category id `"0"` in stream lists, but category `0` is not returned by the category actions.

### 1.5 LiveStream (get_live_streams)

Covers live channels, created channels and radios (radios come after live channels).

```json
{
  "num": 1,
  "name": "SporTV HD",
  "stream_type": "live",
  "stream_id": 101,
  "stream_icon": "https://cdn.example.com/logos/sportv.png",
  "epg_channel_id": "SporTV.br",
  "added": "1764331200",
  "is_adult": 0,
  "category_id": "4",
  "category_ids": [4],
  "custom_sid": "",
  "tv_archive": 0,
  "direct_source": "",
  "tv_archive_duration": 0,
  "thumbnail": ""
}
```

| Field | Type | Value |
|---|---|---|
| `num` | integer | position. Decision: 1 based position of the item in the line's full ordered live list, stable across `category_id` filters and pages. |
| `name` | string | stream name |
| `stream_type` | string | `"live"`, `"created_live"` or `"radio_streams"` |
| `stream_id` | integer | stream id |
| `stream_icon` | string | logo URL, `""` when none |
| `epg_channel_id` | string or null | `xmltv_id` of the mapped EPG channel, `null` when unmapped |
| `added` | string | Unix seconds of creation |
| `is_adult` | integer | `1` when the category is marked adult (`categories.is_adult`), else `0` |
| `category_id` | string | category id, `"0"` when none |
| `category_ids` | array of integer | `[category_id]`, `[]` when none. Bitstream has one category per item. |
| `custom_sid` | string | Enigma2 service reference override, `""` |
| `tv_archive` | integer | `1` when the channel is recorded for catch-up (archive on, archive node set, mode not `direct`), else `0` |
| `direct_source` | string | `""`. Decision: we never expose source URLs to clients, even for `direct` mode streams (the redirect happens at play time). |
| `tv_archive_duration` | integer | days kept (1 to 30), `0` without catch-up |
| `thumbnail` | string | `""` |

Filter `category_id` (integer, `0` or empty means all). Pagination: `params[offset]` and `params[items_per_page]` slice the result **after** the category filter (decision: slicing before filtering returns short pages).

### 1.6 VodStream (get_vod_streams)

```json
{
  "num": 1,
  "name": "The Matrix (1999)",
  "title": "The Matrix",
  "year": "1999",
  "stream_type": "movie",
  "stream_id": 9001,
  "stream_icon": "https://image.tmdb.org/t/p/w600/matrix.jpg",
  "rating": 8.7,
  "rating_5based": 4.4,
  "added": "1764331200",
  "is_adult": 0,
  "plot": "A hacker learns...",
  "cast": "Keanu Reeves, Laurence Fishburne",
  "director": "Lana Wachowski, Lilly Wachowski",
  "genre": "Action, Science Fiction",
  "release_date": "1999-03-31",
  "youtube_trailer": "vKQi3bBA1y8",
  "episode_run_time": 136,
  "category_id": "12",
  "category_ids": [12],
  "container_extension": "mkv",
  "custom_sid": "",
  "direct_source": ""
}
```

| Field | Type | Value |
|---|---|---|
| `num` | integer | stable position, as for live |
| `name` | string | `title (year)` when year is set, else `title` |
| `title` | string | movie name |
| `year` | string | `"1999"`, `""` when unknown |
| `stream_type` | string | `"movie"` |
| `stream_id` | integer | movie id |
| `stream_icon` | string | poster URL or `""` |
| `rating` | number | 0 to 10, one decimal (`8.7`, `8`) ; `0` when unknown |
| `rating_5based` | number | `rating / 2`, one decimal |
| `added` | string | Unix seconds |
| `is_adult` | integer | `1` in an adult category, else `0` |
| `plot`, `cast`, `director`, `genre` | string or null | `null` when empty |
| `release_date` | string or null | `YYYY-MM-DD` |
| `youtube_trailer` | string or null | YouTube id |
| `episode_run_time` | integer or null | minutes (`duration_s / 60` rounded) |
| `category_id` | string | |
| `category_ids` | array of integer | |
| `container_extension` | string | e.g. `"mp4"`, `"mkv"` |
| `custom_sid` | string | `""` |
| `direct_source` | string | `""` |

### 1.7 VodInfo (get_vod_info)

When `vod_id` is not visible to the line or does not exist: `{"info":[],"movie_data":[]}` (decision: the extra empty key avoids null checks in apps).

```json
{
  "info": {
    "tmdb_id": 603,
    "name": "The Matrix",
    "o_name": "The Matrix",
    "cover_big": "https://image.tmdb.org/t/p/w600/matrix.jpg",
    "movie_image": "https://image.tmdb.org/t/p/w600/matrix.jpg",
    "release_date": "1999-03-31",
    "releasedate": "1999-03-31",
    "episode_run_time": 136,
    "youtube_trailer": "vKQi3bBA1y8",
    "director": "Lana Wachowski, Lilly Wachowski",
    "actors": "Keanu Reeves, Laurence Fishburne",
    "cast": "Keanu Reeves, Laurence Fishburne",
    "description": "A hacker learns...",
    "plot": "A hacker learns...",
    "age": "",
    "country": "US",
    "genre": "Action, Science Fiction",
    "backdrop_path": ["https://image.tmdb.org/t/p/w1280/matrix_bg.jpg"],
    "duration_secs": 8160,
    "duration": "02:16:00",
    "bitrate": 5120,
    "rating": 8.7,
    "subtitles": [{"index": 0, "language": "por", "title": null}],
    "video": {},
    "audio": {}
  },
  "movie_data": {
    "stream_id": 9001,
    "name": "The Matrix (1999)",
    "title": "The Matrix",
    "year": "1999",
    "added": "1764331200",
    "category_id": "12",
    "category_ids": [12],
    "container_extension": "mkv",
    "custom_sid": "",
    "direct_source": ""
  }
}
```

| Field | Type | Notes |
|---|---|---|
| `info.tmdb_id` | integer | `0` when unknown |
| `info.name`, `info.o_name` | string | movie name |
| `info.cover_big`, `info.movie_image` | string | poster URL, `""` |
| `info.release_date`, `info.releasedate` | string | `YYYY-MM-DD` or `""` |
| `info.episode_run_time` | integer | minutes, `0` when unknown |
| `info.youtube_trailer`, `info.director`, `info.actors`, `info.cast`, `info.description`, `info.plot`, `info.age`, `info.country`, `info.genre` | string | `""` when unknown; `actors` mirrors `cast`, `description` mirrors `plot` |
| `info.backdrop_path` | array of string | may be `[]` |
| `info.duration_secs` | integer | `0` when unknown |
| `info.duration` | string | `HH:MM:SS` |
| `info.bitrate` | integer | kbps from ffprobe, `0` when unknown |
| `info.rating` | number | two decimals at most |
| `info.subtitles` | array | `{index: integer, language: string or null, title: string or null}` from ffprobe |
| `info.video`, `info.audio` | object | ffprobe stream summary (`codec_name`, `width`, `height`, `channels`, ...), `{}` when not probed. Decision: kept, as the original Xtream API sent them. |
| `movie_data.*` | | as in VodStream; `year` is a string |

### 1.8 Series (get_series)

```json
{
  "num": 1,
  "name": "Breaking Bad (2008)",
  "title": "Breaking Bad",
  "year": "2008",
  "stream_type": "series",
  "series_id": 77,
  "cover": "https://image.tmdb.org/t/p/w600/bb.jpg",
  "plot": "A chemistry teacher...",
  "cast": "Bryan Cranston, Aaron Paul",
  "director": "Vince Gilligan",
  "genre": "Drama, Crime",
  "release_date": "2008-01-20",
  "releaseDate": "2008-01-20",
  "last_modified": "1795700000",
  "rating": "9",
  "rating_5based": 4.5,
  "backdrop_path": ["https://image.tmdb.org/t/p/w1280/bb_bg.jpg"],
  "youtube_trailer": "HhesaQXLuRY",
  "episode_run_time": "47",
  "category_id": "20",
  "category_ids": [20]
}
```

| Field | Type | Notes |
|---|---|---|
| `num` | integer | stable position |
| `name` | string | `title (year)` or `title` |
| `title`, `year` | string | `year` `""` when unknown |
| `stream_type` | string | `"series"` |
| `series_id` | integer | |
| `cover` | string | |
| `plot`, `cast`, `director`, `genre`, `release_date`, `releaseDate` | string | `""` when unknown; `releaseDate` duplicates `release_date` |
| `last_modified` | string | Unix seconds of the newest episode or series change |
| `rating` | string | rating rounded to an integer, as a string (`"9"`). This inconsistency with VOD is how every Xtream panel does it; apps depend on it. |
| `rating_5based` | number | one decimal |
| `backdrop_path` | array of string | `[]` when none (never null) |
| `youtube_trailer` | string | |
| `episode_run_time` | string | minutes, `""` when unknown |
| `category_id` | string | |
| `category_ids` | array of integer | |

Order: bouquet order, or newest `last_modified` first when `settings.client_api.vod_sort_newest` is on.

### 1.9 SeriesInfo (get_series_info)

When `series_id` is not visible or does not exist: `[]`.

```json
{
  "seasons": [
    {"air_date": "2008-01-20", "episode_count": 7, "id": 3572, "name": "Season 1", "overview": "", "season_number": 1,
     "cover": "https://image.tmdb.org/t/p/w600/bb_s1.jpg", "cover_big": "https://image.tmdb.org/t/p/w600/bb_s1.jpg"}
  ],
  "info": {
    "name": "Breaking Bad (2008)", "title": "Breaking Bad", "year": "2008", "cover": "https://image.tmdb.org/t/p/w600/bb.jpg",
    "plot": "A chemistry teacher...", "cast": "Bryan Cranston, Aaron Paul", "director": "Vince Gilligan", "genre": "Drama, Crime",
    "release_date": "2008-01-20", "releaseDate": "2008-01-20", "last_modified": "1795700000", "rating": "9", "rating_5based": 4.5,
    "backdrop_path": ["https://image.tmdb.org/t/p/w1280/bb_bg.jpg"], "youtube_trailer": "HhesaQXLuRY", "episode_run_time": "47",
    "category_id": "20", "category_ids": [20]
  },
  "episodes": {
    "1": [
      {
        "id": "50123",
        "episode_num": 1,
        "title": "Breaking Bad - S01E01 - Pilot",
        "container_extension": "mkv",
        "info": {
          "tmdb_id": 62085, "releasedate": "2008-01-20", "plot": "A chemistry teacher...", "duration_secs": 3480, "duration": "00:58:00",
          "movie_image": "https://image.tmdb.org/t/p/w300/s01e01.jpg", "cover_big": "https://image.tmdb.org/t/p/w300/s01e01.jpg",
          "bitrate": 4200, "rating": 8.2, "season": 1, "video": {}, "audio": {}
        },
        "subtitles": [],
        "custom_sid": "",
        "added": "1764331200",
        "season": 1,
        "direct_source": ""
      }
    ]
  }
}
```

| Field | Type | Notes |
|---|---|---|
| `seasons[]` | array of object | one per season that has episodes: `air_date` string, `episode_count` integer, `id` integer (season id), `name` string, `overview` string, `season_number` integer, `cover` string, `cover_big` string |
| `info` | object | same fields as a Series row without `num`, `stream_type`, `series_id` |
| `episodes` | object | Decision: always a JSON object keyed by the season number as a string (`"0"` for specials), even when keys are contiguous from 0, and `{}` when there are no episodes. |
| `episodes[s][].id` | string | episode id (the stream id used in `/series/` URLs). String, as original Xtream. |
| `episode_num` | integer | |
| `title` | string | `{series title} - S{ss}E{ee} - {episode title}`, or without the last part when the episode has no title |
| `container_extension` | string | |
| `info` | object | `tmdb_id` integer, `releasedate` string, `plot` string, `duration_secs` integer, `duration` string, `movie_image` string, `cover_big` string (falls back to the series cover), `bitrate` integer, `rating` number, `season` integer, `video` object, `audio` object |
| `subtitles` | array | as in VodInfo |
| `custom_sid` | string | `""` |
| `added` | string | Unix seconds |
| `season` | integer | season number |
| `direct_source` | string | `""` |

Episodes are sorted by season then episode number.

### 1.10 EPG actions

`stream_id` is one id, or a comma separated list. With a list, or with the `multi` parameter present, the listings are an object keyed by stream id (`{"101":[...],"102":[...]}`); otherwise an array. Unknown or invisible ids give no rows.

`title` and `description` are **standard base64** (with `+`, `/` and `=` padding) of the UTF-8 text.

Row fields, in this order:

| Field | Type | get_short_epg | get_simple_data_table | get_epg |
|---|---|---|---|---|
| `id` | string | yes | yes | yes |
| `epg_id` | string | yes | yes | yes |
| `title` | string (base64) | yes | yes | yes |
| `lang` | string | yes | yes | yes |
| `start` | string `YYYY-MM-DD HH:MM:SS` (integer Unix in get_epg) | yes | yes | yes |
| `end` | string `YYYY-MM-DD HH:MM:SS` (integer Unix in get_epg) | yes | yes | yes |
| `description` | string (base64) | yes | yes | yes |
| `channel_id` | string | yes | yes | yes |
| `start_timestamp` | string, Unix seconds | yes | yes | no |
| `stop_timestamp` | string, Unix seconds | yes | yes | no |
| `end_timestamp` | string, Unix seconds | yes | no | no |
| `stop` | string `YYYY-MM-DD HH:MM:SS` | yes | no | no |
| `now_playing` | integer 0 or 1 | no | yes | no |
| `has_archive` | integer 0 or 1: `1` for a finished programme inside the stored catch-up window (from the later of now minus the days kept and the oldest moment the archive node reports) | no | yes | no |

- `id` is `"{stream_id}{start_unix}"`, unique per programme. `epg_id` is the EPG source id. `channel_id` is the XMLTV channel id.
- Decision: `*_timestamp` fields are strings, as in original Xtream Codes. Smarters and TiviMate parse both; several older apps only parse strings.
- `get_short_epg`: programmes now airing or upcoming, at most `limit` per stream (default 4, maximum 50). Response `{"epg_listings":[...]}`.
- `get_simple_data_table`: programmes from 24 hours ago up to the end of the guide. Response `{"epg_listings":[...]}`.
- `get_epg`: bare array of rows with integer `start`/`end`; `from_now=1` drops finished programmes.

Example:

```json
{"epg_listings":[{"id":"1011795876000","epg_id":"1","title":"RnV0ZWJvbCBhbyB2aXZv","lang":"pt","start":"2026-11-28 14:00:00","end":"2026-11-28 16:00:00","description":"","channel_id":"SporTV.br","start_timestamp":"1795876000","stop_timestamp":"1795883200","end_timestamp":"1795883200","stop":"2026-11-28 16:00:00"}]}
```

## 2. get.php (playlists)

Paths: `/get.php?username=U&password=P&type=T&output=O[&key=K]` and `/playlist/U/P[/T][?output=O&key=K]`.

| Parameter | Values | Default |
|---|---|---|
| `type` | `m3u`, `m3u_plus` | `m3u_plus` |
| `output` | `ts` (alias `mpegts`), `m3u8` (alias `hls`), `mpd` (alias `dash`: `.mpd` links for channels with DASH output, `.ts` for the others), `auto` (alias `none`): live links without extension, the player chooses and the server answers MPEG-TS by default. Any other value is treated as `auto`. | `auto` |
| `key` | comma list of `live`, `created_live`, `radio_streams`, `movie`, `series` | everything |

Other `type` values (Enigma2, dreambox, simple, octagon, ...) answer `400` in v1. `output=rtmp` is treated as `ts`.

Errors are plain HTTP statuses with a one line text body and an `X-BS-Error` header with the code: `401 invalid_credentials`, `403 expired | disabled | banned | restricted | playlist_disabled | output_not_allowed`, `400 unknown_type`, `429 too_many_downloads` (more than 2 concurrent downloads per line), `503 maintenance` with `Retry-After`. Decision: each case gets its own code, never one generic 404 page.

Response headers:

```
Content-Type: audio/x-mpegurl; charset=utf-8
Content-Disposition: attachment; filename="playlist_U_plus.m3u"     (m3u: playlist_U.m3u)
Cache-Control: no-store
Access-Control-Allow-Origin: *
```

### 2.1 Format

Line endings are `\r\n` for entries (as every Xtream panel), header line ends with `\n`. Header:

```
#EXTM3U x-tvg-url="{base}xmltv.php?username=U&password=P" url-tvg="{base}xmltv.php?username=U&password=P"
```

`type=m3u` header is just `#EXTM3U`.

Entry, `type=m3u_plus`, live / created / radio:

```
#EXTINF:-1 tvg-id="SporTV.br" tvg-name="SporTV HD" tvg-logo="https://cdn.example.com/logos/sportv.png" group-title="Sports",SporTV HD
http://tv.example.com:80/joao2291/k8Jw2pQz/101.ts
```

Movie and episode (no `tvg-id`):

```
#EXTINF:-1 tvg-name="The Matrix (1999)" tvg-logo="https://image.tmdb.org/t/p/w600/matrix.jpg" group-title="Movies",The Matrix (1999)
http://tv.example.com:80/movie/joao2291/k8Jw2pQz/9001.mkv
#EXTINF:-1 tvg-name="Breaking Bad S01E01" tvg-logo="https://image.tmdb.org/t/p/w300/s01e01.jpg" group-title="Series",Breaking Bad S01E01
http://tv.example.com:80/series/joao2291/k8Jw2pQz/50123.mkv
```

Entry, `type=m3u`:

```
#EXTINF:-1,SporTV HD
http://tv.example.com:80/joao2291/k8Jw2pQz/101.ts
```

Rules:

- `tvg-id` is the mapped `xmltv_id`, `""` when unmapped (attribute kept, empty).
- `tvg-name` and the text after the comma: live name; movie `title (year)`; episode `{series title} S{ss}E{ee}`.
- `tvg-logo`: stream logo, movie poster, episode image or the series cover; `""` when none.
- `group-title`: category name. Items without category get no `group-title` attribute.
- Double quotes inside attribute values are replaced by `'`; line breaks in names are replaced by spaces.
- Order: live and created channels, then radios, then movies, then series episodes (series in bouquet order, season and episode ascending). Within each kind, the line's bouquet order.
- `key` selects kinds, in the fixed order above. Decision: `created_live` and `radio_streams` work on their own; `live` includes created channels.
- Live URLs use the short form `{base}U/P/{id}.{ext}` with `ext` = `ts` or `m3u8` from `output`, or `{base}U/P/{id}` with no extension when `output` is missing or `auto`. Movie URLs `{base}movie/U/P/{id}.{container}`, episodes `{base}series/U/P/{id}.{container}`.
- Username and password are percent encoded as path segments (RFC 3986) when they contain characters outside `A-Z a-z 0-9 - . _ ~`. Without it, `/`, `#` or `?` break the link.
- Catch-up channels (m3u_plus only) get `catchup="xc" catchup-days="N" catchup-source="{base}timeshift/U/P/{duration:60}/{utc}/{id}.ts" timeshift="N"`. `catchup="xc"` is what TiviMate, OTT Navigator and Kodi IPTV Simple read; `catchup-source` uses their placeholders (`{utc}` is Unix seconds, so no timezone guess); `timeshift=` is for older apps.
- Adult categories keep their `group-title`. Lines with `hide_adult` do not get adult items at all.
- `#EXT-X-SESSION-DATA` is not emitted.

## 3. xmltv.php

Paths: `/xmltv.php?username=U&password=P[&gzip=1]`, `/epg/U/P`, `/epg/U/P/gz`.

Same authentication and errors as `get.php`. The file is prebuilt after each EPG import per bouquet set and served with `http.ServeContent` (supports `Range`, `If-Modified-Since`, `Content-Length`).

Headers: `Content-Type: application/xml; charset=utf-8` and `Content-Disposition: attachment; filename="epg.xml"`. With `gzip=1`: `Content-Type: application/gzip`, filename `epg.xml.gz`. Clients sending `Accept-Encoding: gzip` without `gzip=1` get the plain document with `Content-Encoding: gzip`.

Document (standard XMLTV, one element per line):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE tv SYSTEM "xmltv.dtd">
<tv generator-info-name="My IPTV" generator-info-url="http://tv.example.com/">
  <channel id="SporTV.br">
    <display-name>SporTV HD</display-name>
    <icon src="https://cdn.example.com/logos/sportv.png"/>
  </channel>
  <programme start="20261128140000 -0300" stop="20261128160000 -0300" channel="SporTV.br">
    <title lang="pt">Futebol ao vivo</title>
    <desc lang="pt">Rodada final.</desc>
  </programme>
</tv>
```

- Channels: one per distinct `xmltv_id` mapped to a visible live, created or radio stream. `display-name` is the stream name (what the user sees in the playlist), `icon` the stream logo when set.
- Programmes: only of those channels, from 24 hours ago to the end of the guide, sorted by channel then start.
- Times: `YYYYMMDDHHMMSS ±HHMM` in the panel timezone. `lang` attribute only when known. Text is XML escaped.

## 4. Stream URLs

### 4.1 Accepted forms

`{id}` is digits only. `{ext}` is `ts`, `m3u8` or `mpd` for live, the container for VOD.

| Form | Content | Output |
|---|---|---|
| `/live/U/P/{id}.ts` | live, created, radio | MPEG-TS |
| `/live/U/P/{id}.m3u8` | live, created, radio | HLS |
| `/live/U/P/{id}.mpd` | live with `dash_output` on | MPEG-DASH (`application/dash+xml`) |
| `/live/U/P/{id}` | live, created, radio | MPEG-TS |
| `/U/P/{id}.ts`, `/U/P/{id}.m3u8`, `/U/P/{id}` | live, created, radio (short legacy form, used in playlists) | as above |
| `/movie/U/P/{id}.{container}` | movie | file (Range supported) |
| `/series/U/P/{id}.{container}` | episode | file (Range supported) |
| `/streaming/live.php?username=U&password=P&stream={id}&extension={ext}` | legacy XC | 302 to `/live/U/P/{id}.{ext}` |
| `/timeshift/U/P/{duration}/{start}/{id}.ts` | catch-up | MPEG-TS of the range (Range supported, seeking works) |
| `/timeshift/U/P/{duration}/{start}/{id}.m3u8` | catch-up | HLS VOD playlist (`EXT-X-PLAYLIST-TYPE:VOD`, `EXT-X-ENDLIST`) |
| `/streaming/timeshift.php?username=U&password=P&stream={id}&start={start}&duration={minutes}[&extension=m3u8]` | legacy XC catch-up | as `/timeshift/` |

### Catch-up (timeshift)

- `{duration}` is minutes (capped at 30 days). `{start}` is `YYYY-MM-DD:HH-MM` or `YYYY-MM-DD:HH-MM-SS` (also `:SS`, `HH:MM`, a space instead of the first `:`), **read in the panel timezone** (`server_info.timezone`, general settings). Digits only is a Unix time (UTC).
- The range is clipped to the stored window (now minus `tv_archive_duration` days, up to now). Outside it, or for a channel without catch-up: `404` with `X-BS-Error: archive_unavailable`. Bad forms: `404 not_found`.
- Same checks as live: credentials, blocks, bouquet membership, `allowed_outputs` (`ts` or `m3u8`), and one connection slot (same Lua reservation; the same line, IP and channel share one slot with live). Then `302` (or proxy) to the archive node with a play token that carries the range.
- The archive node records copy only from its ring, about 10 s MPEG-TS segments cut at keyframes, in hourly files with an index. A node that does not run the channel pulls it through the server tree relay, never from the source.

### Adaptive HLS (master playlist)

A live channel with qualities (`adaptive_variants` in the admin API, usually its DASH sub channels) answers `/live/U/P/{id}.m3u8` and `/U/P/{id}.m3u8` with a master playlist from the control itself: `200`, `Content-Type: application/vnd.apple.mpegurl`, `Cache-Control: no-store`, no slot. Copy only: every quality is a channel that already plays; nothing is transcoded.

```
#EXTM3U
#EXT-X-VERSION:3
#EXT-X-STREAM-INF:BANDWIDTH=5000000,RESOLUTION=1920x1080,CODECS="avc1.640028,mp4a.40.2"
1021.m3u8?abr=1020
#EXT-X-STREAM-INF:BANDWIDTH=900000,RESOLUTION=640x360
1023.m3u8?abr=1020
```

- One `#EXT-X-STREAM-INF` per quality the line can see (bouquets), highest `BANDWIDTH` first. `BANDWIDTH` is the input bitrate the node last reported (bits/s), `RESOLUTION` the picture size read from the stream, `CODECS` the RFC 6381 names (H.264 profile and level from the SPS; `aac` is `mp4a.40.2`, `ac3` `ac-3`, `eac3` `ec-3`, `mp3` `mp4a.40.34`). These are kept 30 days after a quality last played. Decision: `CODECS` is left out when any codec has no known name (a wrong value makes players skip the variant), `RESOLUTION` when the size is unknown, and a quality that never played gets an estimated `BANDWIDTH`.
- Each URI is the normal playlist URL of that quality, relative to the request, plus `abr={master id}`. It goes through the same checks, token and slot as any channel. `abr` only counts when the channel really is a quality of that master; otherwise the request is an ordinary one.
- One slot for every quality of one viewer: with `abr`, the slot key is (line, IP, master id), so switching quality reuses the slot (same session id on the node) and a `max_connections` 1 line never gets `429` for it. The node moves the viewer to the new quality on the same session.
- `.ts`, `.mpd` and channels without qualities behave as before. A request with `abr` never gets a master playlist.

For VOD the extension in the URL is not checked against the container (apps sometimes append `.mp4`); the file is served as it is. Unknown extensions on live URLs are treated as `ts`.

The short form only matches when the first segment is not a reserved prefix (`live`, `movie`, `series`, `timeshift`, `epg`, `playlist`, `streaming`, `s`, `api`, `relay`, `metrics`).

### 4.2 Flow

1. The control authenticates the line and checks restrictions, bouquet membership and `allowed_outputs`.
2. It reserves a connection slot (4.4) and picks a node from the stream server tree (least loaded, weight, `max_clients`, node `status`).
3. Response, by node `delivery_mode`:
   - `redirect` (default): `302 Found` with `Location: {scheme}://{public_host}:{port}/s/{token}/stream.ts` (TS), `/s/{token}/index.m3u8` (HLS), `/s/{token}/manifest.mpd` (DASH) or `/s/{token}/file.{container}` (VOD). The scheme is the scheme of the client request (ExoPlayer does not follow http to https redirects). `Cache-Control: no-store`.
   - `proxy`: the control streams the node response through itself (`200`, same headers as the node).
   - `direct` mode streams (and `direct_source` VOD): `302` to the source URL. No slot, no node, no stats.
4. On-demand streams that are not running are started at the same time as the redirect. The node holds the first HLS playlist request up to 10 seconds instead of answering 404.

Token format and validation are defined in `docs/ARCHITECTURE.md` (play token).

Node responses:

- TS: `200`, `Content-Type: video/mp2t`, no `Content-Length`, the stream starts at the last keyframe with fresh PAT/PMT.
- HLS: `Content-Type: application/vnd.apple.mpegurl`, relative segment URIs (`42.ts`), `#EXT-X-VERSION:3`, `#EXT-X-TARGETDURATION`, continuous `#EXT-X-MEDIA-SEQUENCE`, `#EXT-X-DISCONTINUITY` on source switches. Segments `video/mp2t`.
- DASH: `Content-Type: application/dash+xml`, dynamic MPD with `SegmentTemplate` + `SegmentTimeline`, fMP4 segments `init-{rep}.m4s` and `chunk-{rep}-{n}.m4s` (`video/mp4`), `<BaseURL>/s/{token}/</BaseURL>` so the same manifest works in redirect and proxy mode. A cold start answers the first manifest in about 5 seconds (held up to 15, then `503` with `Retry-After: 2`). The token is bound to the format: a DASH token on a TS or HLS path, or the reverse, is `403`. Sessions, slots and bandwidth work as for HLS (timed sessions).
- VOD: `200` or `206` with `Accept-Ranges: bytes`, `Content-Length`, `Content-Range`; `416` on bad ranges. Content types: mp4 and m4v `video/mp4`, mkv `video/x-matroska`, avi `video/x-msvideo`, ts `video/mp2t`, mov `video/quicktime`, others `application/octet-stream`.
- VOD speed limit, when `settings.streaming.vod_speed_limit` is on: the first `vod_limit_percent` (default 20) of the file goes at full speed, every byte past that offset at the content bitrate plus `vod_bitrate_plus` percent (default 60). The bitrate is the probe's, else file size / duration. It applies to movies, episodes and the catch-up `stream.ts` (bitrate from the recorded segments), not to catch-up HLS segments. A Range request past the offset is paced from its first byte, so seeking still works. Restreamer lines (`is_restreamer`) are never limited. The node keeps sendfile: it waits between whole sendfile calls of about 1/5 s of data.

`HEAD` on any stream URL: `200` with the `Content-Type` of the output, no body, no slot reserved.

### 4.3 Errors

Plain text body, `X-BS-Error` header with the code, `Cache-Control: no-store`.

| Status | Code | When |
|---|---|---|
| 401 | `invalid_credentials` | unknown username or wrong password (counts towards the IP block) |
| 403 | `expired`, `disabled`, `banned` | line state. If `settings.client_api.expired_video_url` is set, expired and disabled lines get a `302` to that clip instead. |
| 403 | `restricted` | blocked IP, country, ASN or user agent, or a line restriction |
| 403 | `output_not_allowed` | `ts`, `m3u8` or `mpd` not in the line `allowed_outputs`, HLS / TS disabled in settings, or `.mpd` on a channel without DASH output |
| 404 | `not_found` | no such content, disabled, or not in the line's bouquets (decision: same answer, so ids cannot be probed) |
| 429 | `connection_limit` | slots full and the line policy is `reject` |
| 429 | `rate_limited` | too many requests from the IP, with `Retry-After` |
| 503 | `stream_unavailable` | no node can serve it (no assignment, all nodes offline or full, provider account limit reached), with `Retry-After: 5` |

### 4.4 Connection slots

- `max_connections` per line. A slot is `pending` from the redirect until the node reports `session_start` (expires after 15 s), then `active` while heartbeats arrive (expires 30 s after the last one).
- A new request for the same `(line, client IP, content id)` while a slot is alive reuses that slot (VOD seeks, reconnects, app probes).
- When all slots are taken:
  - `kick_oldest` (default): the new viewer is admitted and the oldest slot is closed, preferring the oldest slot from the same IP. The node drops that viewer.
  - `reject`: `429 connection_limit`.
- `active_cons` in player_api counts pending and active slots.
- `direct` mode is not counted.

### 4.5 Images

With `settings.general.cache_images` on (the default), image URLs in player_api, get.php and xmltv.php that point outside the panel (`stream_icon`, `cover`, `movie_image`, season covers, episode images, `tvg-logo`) become `{base}images/{md5}.{ext}`: `md5` of the original URL, `ext` from it (`.jpg` when unknown). `GET /images/{md5}.{ext}` serves the panel's copy. The first request downloads the original (an image of at most 10 MiB) and keeps it for good: a saved image is never fetched again. When the download fails the answer is `302` to the original. A hash that matches no catalog image is `404`. Series `backdrop_path` lists keep their original URLs.

## 5. What v1 does not serve

Listed so that integrators get a clear answer instead of guessing: `panel_api.php` (disabled response, 1.3), `enigma2.php` (404), `/play/{token}` encrypted links, `/live/{access_token}/...` token URLs, activation codes, `?utc=` catch-up on live URLs, `/thumb/...`, `/subtitle/...`, RTMP, MAG / Stalker portal. MAG and Enigma2 are planned (see `docs/PLAN.md`, "Depois").
