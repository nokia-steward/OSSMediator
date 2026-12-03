---
type: Data Model
title: NHG Inventory Documents
description: Network hardware group inventory flattened for the nhg-data index.
resource: https://github.com/nokia/OSSMediator/blob/develop/ElasticsearchPlugin/pkg/elasticsearch/nhg_data.go
tags: [data, nhg, inventory, opensearch]
timestamp: 2026-02-13T15:46:25+05:30
source_files:
  - ElasticsearchPlugin/pkg/elasticsearch/nhg_data.go
generated_by: catalogify/0.9.2
open_questions:
  - "Is the 15-minute delete-before-push window sufficient when collector polling intervals exceed 15 minutes?"
  - "Are NHG documents expected to be complete snapshots or incremental updates per push?"
---

# NHG Inventory Documents

Files prefixed `network-hardware-groups_<user>_...` contain a JSON array of network hardware group (NHG) records from the NDAC API. ElasticsearchPlugin flattens each NHG into one or more documents (per cluster and hardware set) and indexes them into the `nhg-data` OpenSearch index.

# Schema

## Input (`nhgResponse`)

Array of objects with fields: `nhg_id`, `nhg_alias`, `deployment_type`, `deploy_readiness_status`, `clusters[]`, `nhg_config_status`, `nhg_slice_status_modify_time`, `network_type`, `usb_install_status`, `sla`.

Each cluster contains: `cluster_id`, `cluster_alias`, `hw_set[]`, `cluster_status`, `region`, `location`, geo coordinates, connection statuses, IP addresses, `slice_id`.

## Indexed document (`nhgDetails`)

| Field | Type | Notes |
| --- | --- | --- |
| `nhg_id`, `nhg_alias`, `deployment_type`, etc. | various | Copied from source NHG |
| `cluster` | `Cluster` (optional) | Nested cluster + optional `hw_set` |
| `timestamp` | `time.Time` | UTC ingestion time |

# Flattening rules

For each NHG in the array:

1. **No clusters** → one document with `_id = {metric}_{user}_{nhg_id}`
2. **Cluster with no hw_set** → one document with `_id = {metric}_{user}_{nhg_id}_{cluster_id}`
3. **Cluster with hw_set entries** → one document per hw_set with `_id = {metric}_{user}_{nhg_id}_{cluster_id}_{hw_id}`

`metric` and `user` are parsed from the filename: `network-hardware-groups_<user>_...`.

# Index

| Index | Pattern in DAC template |
| --- | --- |
| `nhg-data` | Included in `dac-index` template (1 shard) |

# Push semantics

Before indexing, `pushNHGData` deletes all documents in `nhg-data` with `timestamp` older than **15 minutes** via `delete_by_query`. This assumes each push is a near-complete snapshot and stale records should be removed.

# Related concepts

- [Elasticsearch integration](../modules/pkg-elasticsearch.md) — `pushNHGData` handler
- [SIMs inventory](sims-inventory.md) — references `nhg_id` in private network details

# Citations

1. `ba77d08` — initial support for network-hardware-groups API indexing.
2. `240767f` — concurrent push changes affecting inventory handlers.
