---
type: Module
title: Elasticsearch Integration Package
description: HTTP client, bulk indexing, retention cleanup, and cluster bootstrap for DAC KPI indices.
resource: https://github.com/nokia/OSSMediator/blob/develop/ElasticsearchPlugin/pkg/elasticsearch/push_data.go
tags: [module, elasticsearch, opensearch, bulk-index]
timestamp: 2026-02-13T15:46:25+05:30
source_files:
  - ElasticsearchPlugin/pkg/elasticsearch/push_data.go
  - ElasticsearchPlugin/pkg/elasticsearch/metric_data.go
  - ElasticsearchPlugin/pkg/elasticsearch/delete_data.go
  - ElasticsearchPlugin/pkg/elasticsearch/configuration.go
  - ElasticsearchPlugin/pkg/elasticsearch/nhg_data.go
  - ElasticsearchPlugin/pkg/elasticsearch/sims_data.go
generated_by: catalogify/0.9.2
open_questions:
  - "Is the 15-minute delete-before-push window for NHG/SIMs indices a hard invariant, or should it scale with collection interval?"
  - "What happens to failedData if the process restarts — is the in-memory retry queue intentionally ephemeral?"
  - "Is InsecureSkipVerify acceptable for all production deployments, or should TLS verification be configurable?"
---

# Responsibilities

The `elasticsearch` package is the core integration layer. It routes incoming collector files to type-specific push handlers, performs bulk `_bulk` indexing over HTTP, retries failures in-memory, bootstraps OpenSearch cluster settings and index templates, manages `core-pm`/`ixr-pm` float mappings via reindex, and runs scheduled retention cleanup (document deletion and monthly radio PM index removal).

# Interfaces

| Symbol | Purpose |
| --- | --- |
| `PushData(filePath, esConf)` | Routes file to FM/PM/NHG/SIMs handler based on filename prefix |
| `PushFailedData(esConf)` | Background retry of in-memory `failedData` queue every 5 minutes |
| `SetConfig(esConf)` | Bootstrap: wildcard deletion, DAC index template, cluster settings |
| `AddPMMapping(esConf, index)` | Ensure float mapping for `core-pm` / `ixr-pm`; reindex if needed |
| `CleanUp(esConf)` | Daily at 01:00 local: delete_by_query + old monthly index removal |
| `waitForElasticsearch(esConf)` | Blocks until OpenSearch responds to GET (5s sleep loop) |
| `httpCall(...)` | Shared authenticated HTTP client (60s default timeout, TLS skip verify) |

### Filename routing (`PushData`)

| Filename prefix | Handler | Target concept |
| --- | --- | --- |
| `fmdata_*` | `pushFMData` | [PM/FM metrics](../data/pm-fm-metrics.md) |
| `pmdata_*` | `pushPMData` | [PM/FM metrics](../data/pm-fm-metrics.md) |
| `network-hardware-groups_*` | `pushNHGData` | [NHG inventory](../data/nhg-inventory.md) |
| `sims_*`, `account-sims_*` | `pushSimsData` | [SIMs inventory](../data/sims-inventory.md) |
| `access-point-sims_*` | `pushAPSimsData` | [SIMs inventory](../data/sims-inventory.md) |

### HTTP endpoints used

| API path | Method | Purpose |
| --- | --- | --- |
| `/_bulk` | POST | Bulk index documents |
| `/_delete_by_query` | POST | Retention document deletion |
| `/_cat/indices/` | GET | List monthly radio PM indices |
| `/_cluster/settings` | PUT | Wildcard deletion + shard/bucket limits |
| `/_index_template/dac-index` | PUT | DAC KPI index template (1 shard) |
| `/_reindex` | POST | Mapping migration for core-pm / ixr-pm |

# Dependencies

| Dependency | Relationship |
| --- | --- |
| [Configuration package](../modules/pkg-config.md) | Receives `ElasticsearchConf` on every call |
| [PM/FM metrics](../data/pm-fm-metrics.md) | Document shapes and index naming for pmdata/fmdata |
| [NHG inventory](../data/nhg-inventory.md) | Document flattening for nhg-data |
| [SIMs inventory](../data/sims-inventory.md) | Document flattening for sims/account/ap indices |
| [Utilities package](../modules/pkg-util.md) | Invoked by watcher on each file write event |

**External packages:** `net/http`, `crypto/tls`, `github.com/sirupsen/logrus`

# Gotchas

- **Bulk batches flush at 2000 records** (`elkNoOfRecordsPerAPI`). Large files are streamed but partial failure mid-file aborts the entire file push.
- **Push retries: 3 immediate attempts, then 5-minute background retry.** After that, payloads accumulate in the process-local `failedData` slice — not persisted across restarts.
- **NHG/SIMs push deletes data older than 15 minutes first.** Each inventory push calls `deleteData` with a 15-minute lookback before re-indexing, assuming full-snapshot semantics.
- **Retention deletes at 01:00 local time.** `delete_by_query` runs across wildcard index patterns (`4g-pm*`, `5g-pm*`, `radio-fm*`, etc.); monthly index deletion only runs when `data_retention_duration > 31` days (`6825683` adjusted threshold from `< 30` to `<= 31`).
- **TLS verification disabled.** `newNetClient` sets `InsecureSkipVerify: true` on all OpenSearch connections.
- **Reindex has no timeout.** `reindexData` passes `timeout=0` to `httpCall`, which can block indefinitely on large indices.
- **Index template applies cluster-wide.** `initialize_cluster_setting` sets `action.destructive_requires_name: false` and creates the `dac-index` template — risky on shared OpenSearch clusters.

# Key files

| File | Role |
| --- | --- |
| `push_data.go` | HTTP client, routing, retry, failed-data queue |
| `metric_data.go` | PM/FM streaming decode and bulk assembly |
| `configuration.go` | Cluster bootstrap and reachability wait |
| `delete_data.go` | Scheduled retention and index lifecycle |
| `nhg_data.go` | NHG inventory flattening |
| `sims_data.go` | SIMs inventory flattening |

# Citations

1. `6825683` — changed monthly index deletion threshold to `data_retention_duration <= 31` (skip deletion).
2. `240767f` — streaming JSON decoder for PM/FM; reduced memory for concurrent pushes.
3. `3022fec` — made cluster bootstrap conditional on `initialize_cluster_setting`.
4. `cc47ed6` — metric_data.go updates for IXR PM support.
