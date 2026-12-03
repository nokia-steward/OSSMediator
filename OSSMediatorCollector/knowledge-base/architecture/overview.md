---
type: Reference
title: OSSMediatorCollector architecture overview
description: Start here — what the OSSMediatorCollector does, how its packages fit together, and where it sits in the wider OSSMediator pipeline.
resource: https://github.com/nokia/OSSMediator/blob/develop/OSSMediatorCollector/README.md
tags: [architecture, overview, collector, ndac, go]
timestamp: 2026-02-13T15:46:25+05:30
source_files:
  - OSSMediatorCollector/README.md
  - OSSMediatorCollector/cmd/collector.go
generated_by: catalogify/0.9.2
open_questions:
  - "Which team owns OSSMediatorCollector in production, and what is the escalation path when collection stops for a customer (the README only says to contact Nokia DAC support for credentials)?"
  - "Is OSSMediatorCollector officially supported on any OS other than Linux? The README states Unix/Linux only, but nothing in the Go code is Linux-specific beyond relative paths and syscall.Stdin in storesecret."
---

# Purpose

OSSMediatorCollector is a long-running, command-line **REST client** for the
Nokia Digital Automation Cloud (NDAC) API gateway. For each configured user
it logs in, discovers the user's active networks, and then polls PM
(performance), FM (fault/alarm), SIM and network-inventory APIs on fixed
intervals, writing every response as a JSON file on local disk. It does not
store anything in a database and has no inbound API of its own.

Downstream, [ElasticsearchPlugin](../../../ElasticsearchPlugin/README.md)
watches those directories and pushes the data into OpenSearch, where the
Grafana dashboards in `MediatorSetup` read it. The collector's on-disk
output is therefore a cross-module contract — see
[Response files](../data/response-files.md).

# High-level structure

```
           conf.json ──► config ──► validator
                              │
  storesecret ──► .secret/ ──►│ (passwords / AD tokens)
                              ▼
 cmd/collector.go ──► ndacapis ─┬─ session-management  (login / refresh / logout)
                                ├─ network-discovery   (NHG, GNG, org/account)
                                ├─ metric-collection   (PM / FM, paginated)
                                └─ sim-collection      (SIM inventory)
                                         │
                                         ▼
                         utils ──► response files + checkpoints
                                         │
                       notifier ◄────────┘ (FM only: webhook alerts)
```

| Concept | Role |
| --- | --- |
| [collector service](../services/collector.md) | Process entry point: flags, logging, auth bootstrap, shutdown hook. |
| [storesecret](../services/storesecret.md) | Separate CLI that captures credentials into `.secret/`. |
| [config](../modules/config.md) | Global `config.Conf` and the per-user runtime state struct. |
| [validator](../modules/validator.md) | Fail-fast checks on `conf.json` at startup. |
| [ndacapis](../modules/ndacapis.md) | Shared HTTP client and the ticker-based scheduler. |
| [session management](../modules/session-management.md) | Token lifecycle for PASSWORD (RBAC) and ADTOKEN (ABAC) users. |
| [network discovery](../modules/network-discovery.md) | Builds the per-user list of NHG/GNG IDs that every data call fans out over. |
| [metric collection](../modules/metric-collection.md) | PM/FM polling with pagination, retry and concurrency limits. |
| [SIM collection](../modules/sim-collection.md) | SIM inventory polling (per-NHG, per-account, per-access-point). |
| [alarm notifier](../modules/alarm-notifier.md) | Optional webhook (MS Teams / JSON) alerts on FM data. |
| [utils](../modules/utils.md) | File output, checkpoints, time windows, secret reading. |
| [NDAC API gateway](../apis/ndac-apigw.md) | The upstream endpoints the collector consumes. |

Operational artifacts: [collector configuration](../operations/collector-config.md),
[alarm notifier configuration](../operations/alarm-notifier-config.md),
[build and packaging](../operations/build-and-packaging.md). On-disk data
contracts: [response files](../data/response-files.md),
[checkpoint files](../data/checkpoint-files.md),
[secret files](../data/secret-files.md).

# Two authentication models

Almost every package branches on `user.AuthType`:

- **`PASSWORD`** (RBAC, the default when `auth_type` is empty) — email +
  password login against the UM APIs; networks come straight from the NHG
  list API.
- **`ADTOKEN`** (ABAC, added in `3713495`) — a pre-issued Azure AD access /
  refresh token pair; networks are resolved through organisation → account
  → NHG, and every data call carries `user_info.org_uuid` /
  `user_info.account_uuid` query parameters.

Expect to touch both branches whenever you change a data-collection path.

# Concurrency model in one paragraph

Each user gets one refresh goroutine and one ticker goroutine per configured
API. `user.RefreshDone` (a channel) gates API calls while a token refresh is
in flight; `user.NhgMux` (RW mutex) protects the discovered network lists;
`activeAPIs` (package-level map) prevents a slow API run from overlapping
with its next tick; and `max_concurrent_process` bounds fan-out across
networks within one run. The combined NHG + GNG discovery loop exists
because running them as independent tickers delayed collection (`500a405`).

# Runtime layout and working directory

The collector resolves several paths **relative to its current working
directory**: `./checkpoints`, `.secret/`, and
`../resources/alarm_notifier.yaml`. It is designed to be started from the
installed `bin/` directory (the Docker image sets `WORKDIR /collector/bin`).
Starting it elsewhere silently loses checkpoints, credentials and alarm
config.

# Citations

1. `3713495` — merging token based auth code (introduces ADTOKEN/ABAC).
2. `500a405` — Bug fix for concurrent nhg and gngn API call.
3. `c2598f1` — 4.6.2 changes (proxy, timeout).
