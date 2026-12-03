---
type: Configuration
title: Plugin Configuration
description: conf.json schema for source directories, OpenSearch connection, and retention knobs.
resource: https://github.com/nokia/OSSMediator/blob/develop/ElasticsearchPlugin/resources/conf.json
tags: [configuration, conf.json, operations]
timestamp: 2026-05-27T10:48:43+05:30
source_files:
  - ElasticsearchPlugin/resources/conf.json
generated_by: catalogify/0.9.2
open_questions:
  - "README references elasticsearch.set_default_setting but the code uses initialize_cluster_setting — is the README field name outdated?"
  - "What is the recommended max_shards_per_node formula for a given data_retention_duration and network size?"
---

# Plugin Configuration

ElasticsearchPlugin reads a single JSON file (default `../resources/conf.json`, override with `-conf_file`). The [Configuration package](../modules/pkg-config.md) parses it into typed structs at startup.

# Schema

```json
{
  "source_dirs": ["<path>"],
  "elasticsearch": {
    "url": "http://localhost:9200",
    "user": "<USERNAME>",
    "password": "<BASE64_PASSWORD>",
    "data_retention_duration": 90,
    "initialize_cluster_setting": true,
    "max_shards_per_node": 2000
  },
  "cleanup_duration": 60,
  "max_concurrent_process": 1
}
```

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `source_dirs` | `string[]` | — | Collector output base paths; must match OSSMediatorCollector `response_dest` |
| `elasticsearch.url` | `string` | `http://localhost:9200` | OpenSearch/Elasticsearch base URL |
| `elasticsearch.user` | `string` | — | Optional basic-auth username |
| `elasticsearch.password` | `string` | — | Optional password, **base64-encoded** in the file |
| `elasticsearch.data_retention_duration` | `int` | `90` | Days to retain data in OpenSearch; `0` disables cleanup |
| `elasticsearch.initialize_cluster_setting` | `bool` | `true` | Apply cluster settings, index template, wildcard deletion |
| `elasticsearch.max_shards_per_node` | `int` | `2000` | Sets `cluster.max_shards_per_node` when bootstrap enabled |
| `cleanup_duration` | `int` | `60` | Minutes before local collector files are deleted; `0` disables |
| `max_concurrent_process` | `int` | `1` | Max concurrent bulk push goroutines |

# Operational guidance

## source_dirs alignment

Each entry must match a collector user's `response_dest` directory. The plugin watches **subdirectories** under each `source_dir` (e.g. `pmdata`, `fmdata`, and API-specific folders).

## max_concurrent_process sizing

README suggests scaling by network size:

| Network size | Suggested value |
| --- | --- |
| Small (1 NHG) | 1 |
| Medium (5 NHG) | 10 |
| Large (20 NHG) | 50 |
| XL (50 NHG) | 100 |
| XXL (150 NHG) | 200 |

Higher values increase CPU/memory usage on the plugin host and load on OpenSearch.

## initialize_cluster_setting effects

When `true`, the plugin applies:

- `action.destructive_requires_name: false` (transient)
- Index template `dac-index` for all DAC KPI patterns (1 shard each)
- `cluster.max_shards_per_node`, `search.max_buckets: 100000`, `script.max_compilations_rate: 2000/5m`

Set to `false` on shared clusters and apply these settings manually.

## Deployment artifacts

Packaged zip layout (`make build_package`):

```
bin/elasticsearchplugin
resources/conf.json
```

MediatorSetup ships a copy as `plugin_conf.json` — changes to this schema typically co-change with MediatorSetup (lift 2.02).

# Related concepts

- [Configuration package](../modules/pkg-config.md) — parser and validation
- [ElasticsearchPlugin service](../services/elasticsearch-plugin.md) — CLI flag `-conf_file`

# Citations

1. `3022fec` — added `initialize_cluster_setting` field.
2. `240767f` — added `max_concurrent_process` with default 1.
