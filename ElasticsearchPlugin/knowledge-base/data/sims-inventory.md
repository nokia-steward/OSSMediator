---
type: Data Model
title: SIMs Inventory Documents
description: SIM, account-SIM, and access-point-SIM subscription documents.
resource: https://github.com/nokia/OSSMediator/blob/develop/ElasticsearchPlugin/pkg/elasticsearch/sims_data.go
tags: [data, sims, inventory, opensearch]
timestamp: 2026-02-13T15:46:25+05:30
source_files:
  - ElasticsearchPlugin/pkg/elasticsearch/sims_data.go
generated_by: catalogify/0.9.2
open_questions:
  - "When PrivateNetworkDetails entries have empty nhg_id, are they intentionally excluded from indexing?"
  - "Is account-sims-data distinguished from sims-data only by filename prefix, or also by document content?"
---

# SIMs Inventory Documents

ElasticsearchPlugin indexes three related inventory types from collector files. All use bulk `/_bulk` indexing and a **15-minute delete-before-push** window on their target indices.

# SIMs and account-SIMs (`pushSimsData`)

## Input

Filename prefixes: `sims_<accountId>_...` or `account-sims_<accountId>_...`

JSON shape (`simsResponse`):

```json
{
  "subsc": [{
    "apn_id": "...",
    "imsi": "...",
    "private_network_details": [{ "nhg_id": "...", "ue_ip": "...", ... }]
  }]
}
```

## Indexed document (`simsDetails`)

Flattened subscription fields plus optional `private_network_details` (single object, not array).

## Index routing

| Filename prefix | Index |
| --- | --- |
| `sims_*` | `sims-data` |
| `account-sims_*` | `account-sims-data` |

## Document `_id` rules

| Case | `_id` |
| --- | --- |
| No private network details | `{metric}_{accountId}_{imsi}` |
| Per private network (nhg_id non-empty) | `{metric}_{accountId}_{imsi}_{nhg_id}` |

Entries with empty `nhg_id` in `private_network_details` are skipped.

Before push, deletes documents older than 15 minutes from **both** `sims-data` and `account-sims-data`.

# Access-point SIMs (`pushAPSimsData`)

## Input

Filename prefix: `access-point-sims_<accountId>_...`

JSON array (`apSimsResponse`) of objects with `access_point_hw_id` and `imsi_details[]`.

## Indexed document (`apSimsDetails`)

One document per IMSI under each access point.

| Field | Source |
| --- | --- |
| `access_point_hw_id` | From parent AP object |
| `imsi_details` | Single `ImsiDetails` per document |
| `timestamp` | UTC ingestion time |

## Index and `_id`

| Index | `_id` |
| --- | --- |
| `ap-sims-data` | `access-point-sims_{accountId}_{ap_hw_id}_{imsi}` |

Deletes documents older than 15 minutes from `ap-sims-data` before push.

# Index template coverage

All three indices are listed in the `dac-index` template created by [Elasticsearch integration](../modules/pkg-elasticsearch.md):

`nhg-data`, `sims-data`, `account-sims-data`, `ap-sims-data`

# Related concepts

- [NHG inventory](nhg-inventory.md) — `nhg_id` referenced in SIM private network details
- [Elasticsearch integration](../modules/pkg-elasticsearch.md) — routing via `PushData`

# Citations

1. `ba77d08` — added access-point-sims API support.
2. `240767f` — concurrent indexing changes for inventory handlers.
