---
type: Data Model
title: Response files (collector output contract)
description: Directory layout, file-naming scheme and JSON content of the response files the collector writes under each user's response_dest — the contract ElasticsearchPlugin reads.
resource: https://github.com/nokia/OSSMediator/blob/develop/OSSMediatorCollector/pkg/utils/file_utils.go
tags: [data, files, output, contract, elasticsearchplugin]
timestamp: 2024-09-18T11:41:49+05:30
source_files:
  - OSSMediatorCollector/pkg/utils/file_utils.go
generated_by: catalogify/0.9.2
open_questions:
  - "Which component deletes processed response files: ElasticsearchPlugin, a cleanup job, or the operator? The collector never removes them, so response_dest grows without bound otherwise."
  - "Is the file-name grammar (especially the fmdata_<metric_type>_<type>_<nhg> ordering) considered a stable interface for third-party consumers, or only for ElasticsearchPlugin?"
---

# Purpose

The collector's only output is JSON files on disk. Downstream,
[ElasticsearchPlugin](../../../ElasticsearchPlugin/README.md) is pointed at
the same directories through its `source_dirs`. It watches each
sub-directory for new files and picks a handler by directory or file-name
prefix (`fmdata`, `pmdata`, `network-hardware-groups`, `sims`,
`account-sims`, `access-point-sims`). Renaming a directory or reordering a
file-name segment here breaks ingestion there.

# Schema

## Directory layout

```text
<users[].response_dest>/
  <basename(api)>/            # one per configured API, created at startup
    <file name>.json
```

`basename(api)` is the last path segment, e.g. `pmdata`, `fmdata`,
`network-hardware-groups`, `generic-network-groups`, `sims`,
`account-sims`, `access-point-sims`, `organizations`, `accounts`.

## File-name grammar

| API basename | File name (before `.json`) |
| --- | --- |
| `pmdata`, `fmdata` | `<base>[_<metric_type>][_<type>][_<nhg_id>]_response_<unix_ts>[_<n>]` |
| `network-hardware-groups`, `generic-network-groups` | `<base>_<email>_response_<unix_ts>[_<n>]` |
| contains `sims` | `<base>_<nhg_id>…` for per-NHG SIMs, otherwise `<base>_<email>…`, then `_response_<unix_ts>[_<n>]` |
| `organizations`, `accounts` | `<base>_<email>[_<org_uuid>]_response_<unix_ts>[_<n>]` |

`<unix_ts>` is seconds since epoch at write time. `<n>` is a collision
counter starting at 1.

Examples: `fmdata_ALL_HISTORY_<nhg>_response_1767225600.json`,
`pmdata_CORE_<nhg>_response_1767225600_1.json`.

## File content

| Directory | JSON written |
| --- | --- |
| `pmdata`, `fmdata` | The page's `data` array, verbatim (one file per page). |
| `network-hardware-groups` | The full `network_info` array (unfiltered). |
| `generic-network-groups` | The full `gng_info` array. |
| `sims`, `account-sims` | `{email_id, total_sims, in_use_sims, subsc, requested_sims}` per page. |
| `access-point-sims` | `access_point_imsi_details` array. |
| `organizations` / `accounts` | `organization_details` / `account_details` arrays. |

Compact JSON by default; indented when `pretty_response` is true.

# Relationships

- Written by `WriteResponse` in [utils](../modules/utils.md), called from
  [metric collection](../modules/metric-collection.md),
  [SIM collection](../modules/sim-collection.md) and
  [network discovery](../modules/network-discovery.md).
- Directories are pre-created by the [collector](../services/collector.md)
  at startup.

Co-change: `OSSMediatorCollector/resources` and
`ElasticsearchPlugin/resources` change together in 55% of the latter's
commits (lift 6.1). `ElasticsearchPlugin` touches `OSSMediatorCollector` in
82% of its commits (lift 3.3). Neither module imports the other; this file
contract (plus the matching config samples) is what couples them.

# Gotchas

- **One file per page, not per call.** A paginated PM call produces many
  files. Consumers must not assume one file per interval.
- **The NHG ID suffix on PM/FM files is load-bearing.** It was added with the
  multi-user data-loss fix (`c968ea5`), so files for different networks in
  the same second do not collide.
- **Network list files are unfiltered.** `slice_ids` filtering affects which
  networks are *polled*, but the NHG/GNG list file still contains every
  network the API returned.

# Citations

1. `c968ea5` — fix for radio alarm and multi users apis.
