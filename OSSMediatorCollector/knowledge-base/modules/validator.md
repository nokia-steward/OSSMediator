---
type: Module
title: validator package
description: Fail-fast validation of the loaded collector configuration — required APIs, PM/FM type combinations, delay/limit ranges and proxy settings.
resource: https://github.com/nokia/OSSMediator/blob/develop/OSSMediatorCollector/pkg/validator/validator.go
tags: [module, validation, configuration]
timestamp: 2026-02-13T15:46:25+05:30
source_files:
  - OSSMediatorCollector/pkg/validator/validator.go
generated_by: catalogify/0.9.2
open_questions:
  - "Since 4.6.0 removed the per-type alarm calls, should fmdata metric_type still accept RADIO/DAC/CORE/APPLICATION/IXR, or only ALL?"
  - "Should sim_apis, users[].response_dest, users[].email_id and users[].auth_type values also be validated? Today an invalid auth_type is only caught indirectly at login time."
  - "Is the 1–15 minute range for `delay` derived from NDAC data-availability latency, and is 15 tied to the scheduler's 15-minute alignment?"
---

# Responsibilities

`pkg/validator` exposes one function, `ValidateConf`, called once by
[collector](../services/collector.md) right after
[config](config.md) is loaded. It returns the first violation it finds as an
error, and `main` treats that as fatal. It is pure (no I/O) and has no
side effects.

# Interfaces

| Symbol | Purpose |
| --- | --- |
| `ValidateConf(conf)` | Returns the first configuration error, or nil. |
| `isURLValid(baseURL)` | `url.ParseRequestURI` check for `base_url`. |

# Rules enforced

| Area | Rule |
| --- | --- |
| Users / APIs | At least one user and one `metric_apis` entry. |
| `base_url` | Must parse as a request URI. |
| `list_network_api` | Present, `nhg_api` non-empty, `interval` non-zero. |
| `metric_apis[]` | `api` non-empty, `interval` non-zero. |
| PM (`api` contains `pm`) | `type` empty; `metric_type` ∈ RADIO, EDGE, CORE, APPLICATION, IXR. |
| FM (`api` contains `fm`) | `type` ∈ HISTORY, ACTIVE; `metric_type` ∈ ALL, RADIO, DAC, CORE, APPLICATION, IXR. |
| `um_api` | `login`, `logout`, `refresh` all non-empty (even for ADTOKEN-only setups). |
| `delay` | 1–15 inclusive. |
| `limit` | 1–10000. |
| `proxy` | When enabled: `mode` ∈ CONFIG, SYSTEM; CONFIG requires a parseable non-empty `url`. |

# Dependencies

- Reads the `Config` type from [config](config.md).
- No external dependencies beyond the standard library.

# Gotchas

- **PM/FM detection is a substring match on the API path** (`"pm"` /
  `"fm"`). Any future endpoint whose path happens to contain those letters
  will be held to PM/FM rules. The PM/FM type checks were introduced with
  the EDGE/CORE PM work (`a0160bd`) and tightened for radio alarms
  (`c968ea5`).
- **`ALL` is the only FM metric type the shipped config uses.** 4.6.0
  replaced per-domain alarm calls with a single `ALL` call (`c083a71`); the
  older values are still accepted here.
- **Proxy validation landed with proxy support** (`c2598f1`); an enabled
  proxy with an unknown mode fails startup rather than silently going
  direct.
- **`list_network_api` is mandatory** since the NHG/GNG config merge
  (`500a405`).

# Citations

1. `a0160bd` — changes for EDGE/CORE pm API.
2. `c968ea5` — fix for radio alarm and multi users apis.
3. `c083a71` — 4.6.0 changes.
4. `c2598f1` — 4.6.2 changes (proxy validation).
5. `500a405` — Bug fix for concurrent nhg and gngn API call.
