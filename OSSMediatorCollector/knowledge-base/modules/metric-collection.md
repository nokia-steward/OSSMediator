---
type: Module
title: Metric collection (PM / FM data)
description: Polls the NDAC pmdata and fmdata APIs for every discovered network with bounded concurrency, pagination via search_after_key, retry on 500s, checkpointing, alarm notification and JSON file output.
resource: https://github.com/nokia/OSSMediator/blob/develop/OSSMediatorCollector/pkg/ndacapis/metric_apis.go
tags: [module, pm, fm, polling, pagination, retry, concurrency]
timestamp: 2026-04-23T18:02:56+05:30
source_files:
  - OSSMediatorCollector/pkg/ndacapis/metric_apis.go
generated_by: catalogify/0.9.2
open_questions:
  - "Only errors whose text contains \"500\" are retried on the first page; 502/503/504 are not. Is that intentional?"
  - "When pagination fails, the whole call is repeated from index 0 with the original time window, after earlier pages were already written to disk. Does ElasticsearchPlugin de-duplicate those records, or are duplicates acceptable?"
  - "The 404 \"no records found\" case is detected by matching the error string. Is that message part of a stable NDAC API contract?"
  - "Is limit=10000 per page an NDAC hard limit, or could larger pages be used?"
---

# Responsibilities

`metric_apis.go` runs one collection pass for a single `(user, metric API)`
pair. It is called by the [ndacapis](ndacapis.md) ticker for every entry in
`metric_apis`. It skips the run if the session is inactive or the same API
is still running from the previous tick. Otherwise it fans out over the
user's networks, at most `max_concurrent_process` at a time. Each network
request is paginated until `next_record` is 0. Each page is checkpointed,
written to disk and, for FM, handed to the
[alarm notifier](alarm-notifier.md).

# Interfaces

| Symbol | Purpose |
| --- | --- |
| `fetchMetricsData(api, user, txnID, prettyResponse)` | One pass: dedupe via `activeAPIs`, semaphore fan-out over `NhgIDs` / `NhgIDsABAC`. |
| `callMetricAPI(req, retryAttempts, txnID, prettyResponse)` | First page + retry-on-500 + pagination; returns `retryCurrentMsg` when pagination fails. |
| `handlePagination(req, retryAttempts, txnID, prettyResponse)` | Follows `next_record` / `search_after_key` until exhausted. |
| `retryAPICall(req, retryAttempts, txnID, prettyResponse)` | Up to `retryAttempts` immediate retries (no backoff). |
| `callAPI(req, txnID, prettyResponse)` | Builds the GET with query params, decodes, checkpoints, notifies, writes the file. |
| `GetAPIResponse` | Page envelope: `total_num_records`, `num_of_records`, `next_record`, `search_after_key`, `data`, `status`. |
| `Status` / `StatusDescription` / `ErrorResponse` | NDAC status block and RFC-7807-style error body. |
| `apiCallRequest` | Internal per-request state (URL, window, index, org/account). |

# Query parameters sent

| Param | When |
| --- | --- |
| `start_timestamp`, `end_timestamp` | Always, **except** FM with `type: ACTIVE`. |
| `limit`, `index` | Always. |
| `alarm_type` | When `type` is set (FM `ACTIVE` / `HISTORY`). |
| `metric_type` | When set (RADIO, CORE, EDGE, IXR, ALL, …). |
| `search_after_key` | On pages after the first. |
| `aggr` | PM only, when `aggregation` is set. |
| `user_info.org_uuid`, `user_info.account_uuid` | ADTOKEN users. |

Requests send `Accept-Encoding: gzip`; [ndacapis](ndacapis.md) `doRequest`
decompresses.

# Dependencies

- Fan-out targets come from [network discovery](network-discovery.md); read
  under `user.NhgMux.RLock`.
- Waits on `RefreshDone` and uses `SessionToken` from
  [session management](session-management.md).
- Time windows and checkpoints: `GetTimeInterval`,
  `StoreLastReceivedDataTime` in [utils](utils.md) (see
  [checkpoint files](../data/checkpoint-files.md)).
- Output: `WriteResponse` in [utils](utils.md) (see
  [response files](../data/response-files.md)).
- FM pages are passed to `notifier.RaiseAlarmNotification` in
  [alarm notifier](alarm-notifier.md) in a new goroutine.
- External: `github.com/sirupsen/logrus`.

# Gotchas

- **ACTIVE alarms are fetched without a time window.** Since 4.1 the ACTIVE
  FM call omits `start_timestamp` / `end_timestamp` so it returns *all*
  currently active alarms (`086a8ed`). Every ACTIVE run writes the full
  active set again, and downstream consumers must treat it as a snapshot.
- **"No records" has two shapes.** NDAC used to answer 404 "no records
  found"; it can also answer 200 with `num_of_records: 0`. Both are treated
  as empty, not as errors (`d3127cc`, `240767f`).
- **Overlapping runs are dropped, not queued.** The `activeAPIs` key is
  `email_apiBase_metricType[_type]`. Including the email fixed data loss
  when several users polled the same API (`c968ea5`). A run that outlasts
  its interval simply causes the next tick to be skipped.
- **Concurrency is per API run, not global.** `max_concurrent_process`
  bounds NHG fan-out inside one `fetchMetricsData` call (`240767f`). With N
  metric APIs, up to N × `max_concurrent_process` requests can be in flight
  per user.
- **The alarm notifier gets `api.Type` only.** Since 4.6.3 the notifier
  derives the metric type from each alarm's `fm_data_source.metric_type`, so
  `ALL` calls can still be filtered per domain (`ccb4828`).
- **`aggr` is PM-only.** Aggregation applies to IXR, EDGE and CORE PM and is
  ignored for FM (`fb9917f`).

# Citations

1. `086a8ed` — removing start_time and end_time from fmdata ACTIVE api to fetch all active alarms.
2. `d3127cc` — Changes to support http ok response for no records found.
3. `240767f` — Changes for concurrent API calls.
4. `c968ea5` — fix for radio alarm and multi users apis.
5. `ccb4828` — 4.6.3 changes.
6. `fb9917f` — Adding aggregation parameter for IXR, EDGE and CORE pm api.
