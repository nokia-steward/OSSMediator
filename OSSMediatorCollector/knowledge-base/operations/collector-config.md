---
type: Configuration
title: Collector configuration (resources/conf.json)
description: Shape, defaults and validation rules of conf.json — users, API paths and intervals, paging limits, delay, concurrency, proxy and timeout — with sizing guidance.
resource: https://github.com/nokia/OSSMediator/blob/develop/OSSMediatorCollector/resources/conf.json
tags: [configuration, conf-json, operations, sizing]
timestamp: 2026-04-23T18:02:56+05:30
source_files:
  - OSSMediatorCollector/resources/conf.json
  - OSSMediatorCollector/pkg/config/config.go
generated_by: catalogify/0.9.2
open_questions:
  - "MediatorSetup ships its own collector_conf.json and collector_conf_all_api.json; which file is authoritative for deployments, and must they be kept in sync with resources/conf.json by hand?"
  - "Are the max_concurrent_process sizing recommendations in the README (1 for up to 5 edges, 5 for 20, 10 for 50, 20 for 150) measured figures or estimates?"
---

# Purpose

`resources/conf.json` is the only configuration input to the
[collector](../services/collector.md) (path overridable with `-conf_file`).
It is parsed by [config](../modules/config.md) and checked by
[validator](../modules/validator.md); any validation failure stops startup.
The shipped file is a template with placeholders such as `<USER EMAIL>`.
Passwords and tokens never go here; see [secret files](../data/secret-files.md).

# Schema

| Key | Type | Default / constraint | Meaning |
| --- | --- | --- | --- |
| `base_url` | string | must parse as URI | NDAC API gateway base. |
| `users[]` | array | ≥ 1 | One entry per account to collect for. |
| `users[].email_id` | string | — | Login identity; also keys secrets, checkpoints and file names. |
| `users[].auth_type` | string | `PASSWORD` if empty | `PASSWORD` (RBAC) or `ADTOKEN` (ABAC). |
| `users[].response_dest` | string | — | Root directory for [response files](../data/response-files.md). |
| `users[].slice_ids` | [string] | empty = all | Restrict collection to networks whose clusters are all in these slices. |
| `um_api.login` / `refresh` / `logout` | string | all required | PASSWORD session endpoints. |
| `azure_session_api.refresh` | string | — | ADTOKEN refresh endpoint. |
| `userAG_apis.list_orgUUID` / `list_accUUID` | string | — | ADTOKEN org/account listing. |
| `list_network_api.nhg_api` | string | required | NHG list endpoint. |
| `list_network_api.gng_api` | string | optional | GNG (MXIE) list endpoint. |
| `list_network_api.interval` | int (min) | > 0 | Discovery period. |
| `metric_apis[]` | array | ≥ 1 | PM/FM polls: `api`, `interval`, `metric_type`, `type`, `sync_duration`, `aggregation`. |
| `sim_apis[]` | array | optional | SIM polls: `api`, `interval`. |
| `limit` | int | 1–10000 | Page size. |
| `delay` | int (min) | 1–15 | Offset after each quarter-hour before polling starts. |
| `max_concurrent_process` | int | 1 if ≤ 0 | Parallel networks per API run. |
| `pretty_response` | bool | false | Indent output JSON. |
| `proxy.enabled` / `mode` / `url` | bool / string / string | mode ∈ SYSTEM, CONFIG | Outbound proxy for NDAC calls (not for the alarm webhook). |
| `timeout` | int (s) | 120 if ≤ 0 | Per-request HTTP timeout. |

# Shipped defaults (shape)

The template polls PM RADIO every 15 min; PM CORE, EDGE and IXR every 5 min
(with 5m/1m/5m aggregation); FM ACTIVE `ALL` every 30 min; FM HISTORY `ALL`
every 1 min with a 15-minute `sync_duration`; SIM APIs and network discovery
every 60 min. It also sets `limit` 10000, `delay` 10,
`max_concurrent_process` 1 and `timeout` 120.

# Gotchas

- **`list_network_api` replaced `list_nhg_api` / `list_gng_api`** in 4.4
  (`500a405`). Configs that predate it fail validation.
- **`slice_ids` moved from `list_network_api` to each user** in 4.6.0
  (`c083a71`). The old location is silently ignored.
- **Per-domain FM calls were replaced by `metric_type: ALL`** in 4.6.0
  (`c083a71`). Old RADIO/DAC/CORE FM entries still pass validation, but
  they likely overlap with what the `ALL` call already fetches.
- **`proxy` and `timeout` exist since 4.6.2** (`c2598f1`).
- **Every API path is basenamed for its output directory,** so two
  `metric_apis` entries that differ only in `metric_type` or `type` share
  `pmdata/` or `fmdata/` and are told apart by file name.

# Citations

1. `500a405` — Bug fix for concurrent nhg and gngn API call.
2. `c083a71` — 4.6.0 changes.
3. `c2598f1` — 4.6.2 changes.
