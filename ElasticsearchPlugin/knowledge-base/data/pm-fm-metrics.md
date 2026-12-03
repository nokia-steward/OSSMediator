---
type: Data Model
title: PM and FM Metric Documents
description: Bulk-indexed performance and fault-management JSON documents with index naming rules.
resource: https://github.com/nokia/OSSMediator/blob/develop/ElasticsearchPlugin/pkg/elasticsearch/metric_data.go
tags: [data, pm, fm, metrics, opensearch]
timestamp: 2026-02-13T15:46:25+05:30
source_files:
  - ElasticsearchPlugin/pkg/elasticsearch/metric_data.go
generated_by: catalogify/0.9.2
open_questions:
  - "Are radio PM index names tied to ingestion time (currTime) rather than metric timestamp — is that intentional for dashboard queries?"
  - "What is the expected behavior when fmdata files contain records missing event_time — are they silently dropped?"
---

# PM and FM Metric Documents

Collector files prefixed `pmdata_*` and `fmdata_*` contain JSON arrays of metric records. ElasticsearchPlugin streams each array element, assigns an OpenSearch index and document `_id`, and bulk-indexes via `/_bulk`.

# Schema

## PM document (`pmResponse`)

| Field | Type | Source |
| --- | --- | --- |
| `pm_data` | `map[string]interface{}` | Metric values keyed by object type |
| `pm_data_source` | `map[string]interface{}` | Metadata: `hw_id`, `dn`, `timestamp`, `technology` |
| `timestamp` | `time.Time` | Set to `time.Now()` at ingestion (not collector timestamp) |

## FM document (`fmResponse`)

| Field | Type | Source |
| --- | --- | --- |
| `fm_data` | `map[string]interface{}` | Alarm fields: `event_time`, `alarm_identifier`, `fault_id`, `specific_problem` |
| `fm_data_source` | `map[string]interface{}` | Metadata: `dn`, `hw_id`, `metric_type` |
| `timestamp` | `time.Time` | Set to `time.Now()` at ingestion |

Records with `fm_data.event_time == nil` are **skipped** without error.

# Index naming

## Performance metrics (`pushPMData`)

Filename pattern: `pmdata_<metricType>_...` where `metricType` is the second underscore-separated segment.

| metricType | Index pattern | Document `_id` |
| --- | --- | --- |
| `radio` | `{technology}-pm-{objectType}-{MM}-{YYYY}` | `{hw_id}_{eventTime}_{dn}` |
| `core`, `edge`, `ixr`, others | `{metricType}-pm` | `{objectType}_{dn}_{eventTime}` |

For radio PM, `objectType` is derived from the first key in `pm_data`, lowercased and truncated at the last `_`. The month/year in the index name uses **ingestion time** (`currTime`), not the metric's `timestamp` field.

## Fault management (`pushFMData`)

Filename pattern: `fmdata_<baseMetricType>_...`

| baseMetricType | Index | Document `_id` |
| --- | --- | --- |
| `radio` | `radio-fm` | `{hw_id}_{dn}_{alarmID}_{specificProb}_{eventTime}` |
| `all` (multi-type) | `{metric_type}-fm` per record | `{metricType}_{hw_id}_{dn}_{alarmID}[_faultID]_{eventTime}` |
| `core`, `dac`, `application`, `ixr` | `{baseMetricType}-fm` | `{metricType}_{hw_id}_{dn}_{alarmID}[_faultID]_{eventTime}` |

# Mapping

`core-pm` and `ixr-pm` indices use a dynamic template coercing `long` fields under `pm_data` to `float`:

```json
{
  "mappings": {
    "dynamic_templates": [{
      "pm_data": {
        "match_mapping_type": "long",
        "mapping": { "type": "float" }
      }
    }]
  }
}
```

`AddPMMapping` checks existing mappings and may reindex through a `-temp` index if `long` types are detected.

# Examples

Collector file `pmdata_radio_...` containing:

```json
[{
  "pm_data": { "CELL_THROUGHPUT": { "value": 42 } },
  "pm_data_source": {
    "hw_id": "HW001",
    "dn": "SubNetwork=1,MeContext=1",
    "timestamp": "2026-02-13T10:00:00Z",
    "technology": "5G"
  }
}]
```

Bulk line (simplified):

```
{"index": {"_index": "5g-pm-cell-throughput-02-2026", "_id": "HW001_2026-02-13T10:00:00Z_SubNetwork=1,MeContext=1"}}
{"pm_data":{...},"pm_data_source":{...},"timestamp":"2026-02-13T15:46:25+05:30"}
```

# Related concepts

- [Elasticsearch integration](../modules/pkg-elasticsearch.md) — push and mapping logic
- [Plugin configuration](../operations/plugin-configuration.md) — retention duration affects these indices

# Citations

1. `240767f` — streaming JSON decode and concurrent push for large PM/FM files.
2. `cc47ed6` — metric_data.go updates for IXR PM dashboards.
3. `c18df52` — core-pm index mapping changes (float coercion / reindex path).
