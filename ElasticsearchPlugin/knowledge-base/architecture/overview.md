---
type: Reference
title: Architecture Overview
description: Long-running CLI that watches collector output directories and bulk-indexes PM/FM and inventory data into OpenSearch.
resource: https://github.com/nokia/OSSMediator/blob/develop/ElasticsearchPlugin/cmd/main.go
tags: [architecture, elasticsearch, opensearch, pm, fm]
timestamp: 2026-02-13T15:46:25+05:30
source_files:
  - ElasticsearchPlugin/README.md
  - ElasticsearchPlugin/cmd/main.go
generated_by: catalogify/0.9.2
open_questions:
  - "Is ElasticsearchPlugin intended to run as a single instance per collector host, or can multiple instances safely share the same source_dirs?"
  - "What is the supported OpenSearch/Elasticsearch version matrix beyond the 2.19.0 used in unit tests?"
---

# ElasticsearchPlugin

ElasticsearchPlugin is a Unix/Linux command-line service in the OSSMediator suite. It bridges **OSSMediatorCollector** (which writes PM/FM JSON files to local directories) and an **OpenSearch or Elasticsearch** cluster used by Nokia DAC Grafana dashboards.

## High-level flow

```mermaid
flowchart LR
  Collector[OSSMediatorCollector] -->|writes JSON files| FS[source_dirs on disk]
  FS -->|fsnotify Write events| Plugin[ElasticsearchPlugin]
  Plugin -->|/_bulk HTTP POST| OS[OpenSearch / Elasticsearch]
  Plugin -->|daily delete_by_query| OS
  Plugin -->|local file cleanup| FS
```

## Component map

| Component | Role |
| --- | --- |
| [ElasticsearchPlugin service](../services/elasticsearch-plugin.md) | CLI entry point, logging, lifecycle, orchestration |
| [Configuration package](../modules/pkg-config.md) | Parses `conf.json`, validates URL and credentials |
| [Elasticsearch integration](../modules/pkg-elasticsearch.md) | Bulk push, retry, retention, cluster bootstrap |
| [Utilities package](../modules/pkg-util.md) | Directory watching and local file cleanup |
| [Plugin configuration](../operations/plugin-configuration.md) | Runtime knobs: source dirs, retention, concurrency |
| [Build pipeline](../operations/build-and-deploy.md) | Docker build, test against OpenSearch 2.19, zip packaging |

## Data indexed

| Collector API prefix | OpenSearch index | Concept |
| --- | --- | --- |
| `pmdata_*` | `4g-pm-*`, `5g-pm-*`, `core-pm`, `edge-pm`, `ixr-pm` | [PM/FM metrics](../data/pm-fm-metrics.md) |
| `fmdata_*` | `radio-fm`, `core-fm`, `dac-fm`, `application-fm`, `ixr-fm` | [PM/FM metrics](../data/pm-fm-metrics.md) |
| `network-hardware-groups_*` | `nhg-data` | [NHG inventory](../data/nhg-inventory.md) |
| `sims_*`, `account-sims_*` | `sims-data`, `account-sims-data` | [SIMs inventory](../data/sims-inventory.md) |
| `access-point-sims_*` | `ap-sims-data` | [SIMs inventory](../data/sims-inventory.md) |

## External coupling

ElasticsearchPlugin has no import dependency on OSSMediatorCollector, but git history shows tight **logical coupling** (lift 3.3): 82% of ElasticsearchPlugin commits also touch OSSMediatorCollector. The wire contract is the **filesystem layout and filename convention** under `source_dirs` — specifically that `source_dirs` must match the collector's `response_dest` paths, and subdirectories named `pmdata` / `fmdata` are watched for new files.

Changes to collector output format, directory layout, or MediatorSetup `plugin_conf.json` typically require coordinated updates here and in Grafana dashboards under `MediatorSetup/grafana_data/`.

## Startup sequence

On launch (`cmd/main.go`):

1. Parse CLI flags and initialize rotating file logging.
2. Load [configuration](../modules/pkg-config.md) from `conf.json`.
3. Optionally apply OpenSearch cluster settings (`initialize_cluster_setting`).
4. Ensure `core-pm` and `ixr-pm` index mappings exist (float coercion for long fields).
5. Register fsnotify watchers on collector subdirectories.
6. Start background goroutines: event loop, failed-push retry (5 min), OpenSearch retention cleanup (daily at 01:00), local file cleanup.
7. Block on SIGINT/SIGTERM.

## Key design constraints

- **Unix/Linux only** — relies on `fsnotify` and collector directory conventions.
- **Insecure TLS** — HTTP client uses `InsecureSkipVerify: true` for OpenSearch connections.
- **Destructive retention** — deletes documents and monthly radio PM indices by pattern; dangerous on shared clusters with overlapping index names.
- **Single-process concurrency** — `max_concurrent_process` gates parallel bulk pushes (default 1).

## Citations

1. Commit `3022fec` — added `initialize_cluster_setting` config flag to make OpenSearch bootstrap optional.
2. Commit `240767f` — introduced `max_concurrent_process` and streaming JSON decode for PM/FM bulk push.
