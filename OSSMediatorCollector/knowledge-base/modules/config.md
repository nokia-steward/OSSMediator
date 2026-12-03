---
type: Module
title: config package
description: Loads conf.json into the global config.Conf, applies defaults, and defines the per-user runtime state (tokens, network lists, locks) shared by every collector goroutine.
resource: https://github.com/nokia/OSSMediator/blob/develop/OSSMediatorCollector/pkg/config/config.go
tags: [module, configuration, state, concurrency]
timestamp: 2026-04-23T18:02:56+05:30
source_files:
  - OSSMediatorCollector/pkg/config/config.go
generated_by: catalogify/0.9.2
open_questions:
  - "User.IsSessionAlive is read and written from several goroutines without a lock or atomic; is this an accepted benign race, or should it be protected (e.g. atomic.Bool)?"
  - "Is the 120s default request timeout an agreed SLA with the NDAC API gateway or just a safe default?"
  - "Should config.User be split into a pure config struct and a separate runtime-state struct? Today JSON config and mutable runtime state share one type."
---

# Responsibilities

`pkg/config` owns two things. First, the JSON schema of `conf.json` and its
loader, `ReadConfig`, which unmarshals into the package-level `Conf`, trims
whitespace on every URL and identifier, and fills defaults. Second, the
**mutable per-user runtime state** carried on `*config.User` — session
tokens, discovered network IDs, the refresh gate channel and the network
mutex — which every goroutine in [ndacapis](ndacapis.md) reads and writes.
There is no control flow beyond the one-shot load.

# Interfaces

| Symbol | Purpose |
| --- | --- |
| `ReadConfig(confFile)` | Load + trim + defaults into `Conf`; returns an error on read/JSON failure. |
| `Conf` | Global `Config` instance read by every package. |
| `Config` | Top-level schema: `base_url`, `users`, `um_api`, `azure_session_api`, `list_network_api`, `metric_apis`, `sim_apis`, `userAG_apis`, `limit`, `delay`, `max_concurrent_process`, `pretty_response`, `proxy`, `timeout`. |
| `User` | One configured user plus runtime state (see below). |
| `SessionToken` | Access token, refresh token, and JWT-derived `ExpiryTime`. |
| `APIConf` | One polled API: `api`, `type`, `metric_type`, `interval`, `sync_duration`, `aggregation`. |
| `ListNetworkAPIConf` | `nhg_api`, optional `gng_api`, shared `interval`. |
| `UMConf` / `AzureConf` | Login/refresh/logout paths (RBAC) and Azure refresh path (ABAC). |
| `UserAGConf` | ABAC organisation and account listing paths. |
| `ProxyConfig` | `enabled`, `mode` (`SYSTEM`/`CONFIG`), `url`. |
| `OrgDetails` / `AccDetails` / `OrgAccDetails` | ABAC org/account identity attached to each NHG. |

# Runtime state on `User`

| Field | Written by | Read by |
| --- | --- | --- |
| `SessionToken` | [session management](session-management.md) | every API call (`Authorization` header) |
| `RefreshDone` | `RefreshToken` (closed when refresh is done) | every API call blocks on it |
| `IsSessionAlive` | session management, network discovery | metric and SIM collection skip work when false |
| `NhgMux` | — | write-locked by discovery, read-locked by collection |
| `NhgIDs`, `HwIDs` | RBAC [network discovery](network-discovery.md) | metric and SIM collection |
| `NhgIDsABAC`, `HwIDsABAC`, `AccountIDsABAC` | ABAC network discovery | metric and SIM collection |
| `AllowedSliceIDs` | config (`slice_ids`) | network discovery filter |

# Defaults applied by `ReadConfig`

| Field | Default |
| --- | --- |
| `users[].auth_type` | `PASSWORD` when empty |
| `max_concurrent_process` | 1 when ≤ 0 |
| `timeout` | 120 (seconds) when ≤ 0 |

# Dependencies

- Leaf package: no internal imports. Imported by
  [collector](../services/collector.md), [validator](validator.md),
  [ndacapis](ndacapis.md) and [utils](utils.md).
- The JSON shape it defines is documented operationally in
  [collector configuration](../operations/collector-config.md).
- External: `github.com/sirupsen/logrus`.

# Gotchas

- **`RefreshDone` replaced a `sync.WaitGroup`.** API calls used to
  `Wg.Wait()` on the user; 4.6.3 switched to a channel that is closed when a
  refresh completes and re-created before the next one (`ccb4828`). Any new
  API call path must wait on `RefreshDone` (nil-checked) before reading
  `SessionToken`.
- **`slice_ids` lives on the user, not on `list_network_api`.** It was moved
  in 4.6.0 so different users can be restricted to different slices
  (`c083a71`); old configs with `list_network_api.slice_ids` are silently
  ignored.
- **`list_network_api` replaced `list_nhg_api` / `list_gng_api`.** The two
  separate API configs were merged into one struct with a shared interval
  (`500a405`). Old configs fail validation with "list_network_api can't be
  empty".
- **`auth_type` is optional and defaults to PASSWORD** (`dfdbb87`).
- **Proxy and timeout were added in 4.6.2** with the 120s timeout default
  previously hard-coded in ndacapis (`c2598f1`).

# Citations

1. `ccb4828` — 4.6.3 changes (`Wg` → `RefreshDone`).
2. `c083a71` — 4.6.0 changes (`slice_ids` moved to users).
3. `500a405` — Bug fix for concurrent nhg and gngn API call (`ListNetworkAPIConf`).
4. `dfdbb87` — Making auth_type optional and unit test update.
5. `c2598f1` — 4.6.2 changes (proxy, timeout).
6. `240767f` — Changes for concurrent API calls (`max_concurrent_process`).
