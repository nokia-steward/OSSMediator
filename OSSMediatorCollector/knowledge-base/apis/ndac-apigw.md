---
type: API Resource
title: NDAC API gateway endpoints consumed by the collector
description: The upstream NDAC REST endpoints the collector calls — session, organisation/account, network listing, PM/FM and SIM APIs — with methods, parameters and response envelopes.
resource: https://github.com/nokia/OSSMediator/blob/develop/OSSMediatorCollector/resources/conf.json
tags: [api, ndac, rest, upstream, contract]
timestamp: 2026-04-23T18:02:56+05:30
source_files:
  - OSSMediatorCollector/resources/conf.json
  - OSSMediatorCollector/pkg/ndacapis/um_apis.go
  - OSSMediatorCollector/pkg/ndacapis/list_nhg_api.go
  - OSSMediatorCollector/pkg/ndacapis/list_gng_api.go
  - OSSMediatorCollector/pkg/ndacapis/user_AG_mgmt_api.go
  - OSSMediatorCollector/pkg/ndacapis/metric_apis.go
  - OSSMediatorCollector/pkg/ndacapis/sim_apis.go
generated_by: catalogify/0.9.2
open_questions:
  - "Is there a published NDAC API gateway specification (OpenAPI or similar) that this concept should link to as the source of truth?"
  - "Is the API gateway's rate limit per user documented? The collector has no client-side rate limiting beyond max_concurrent_process."
---

# Overview

The collector is a pure client of the NDAC API gateway (default base URL
`https://console.dac.nokia.com/api/ndac/v2`). All paths below are
configurable in [collector configuration](../operations/collector-config.md)
and appended to `base_url`. Every call carries the raw access token in the
`Authorization` header (no `Bearer` prefix). Every JSON body carries a
`status` block; anything other than `status.status_code == "SUCCESS"` is
treated as an error by `checkStatusCode` in [ndacapis](../modules/ndacapis.md).

# Endpoints

| Config key (default path) | Method | Caller | Notes |
| --- | --- | --- | --- |
| `um_api.login` (`/login-session`) | POST | [session management](../modules/session-management.md) | Body `{email_id, password}` → `uat.access_token`, `rt.refresh_token`. PASSWORD users. |
| `um_api.refresh` (`/refresh-session`) | POST | session management | Body `{refresh_token}`. PASSWORD users. |
| `um_api.logout` (`/logout-session`) | POST | session management | Body `{refresh_token}`. PASSWORD users only. |
| `azure_session_api.refresh` (`/azure-refresh-sessions`) | POST | session management | Returns `token.access_token`, `token.refresh_token`. ADTOKEN users. |
| `userAG_apis.list_orgUUID` (`/organizations`) | POST `{}` | [network discovery](../modules/network-discovery.md) | → `organization_details[]`. ADTOKEN users. |
| `userAG_apis.list_accUUID` (`/organizations/{org_uuid}/accounts`) | POST `{}` | network discovery | → `account_details[]`. ADTOKEN users. |
| `list_network_api.nhg_api` (`/network-hardware-groups`) | GET | network discovery | → `network_info[]` with `nhg_id`, `nhg_config_status`, `clusters[].slice_id`, `clusters[].hw_set[].hw_id`. |
| `list_network_api.gng_api` (`/generic-network-groups`) | GET | network discovery | → `gng_info[]` with `gng_id`, `admin_state`, `slice_id`. MXIE networks. |
| `metric_apis[]` (`/network-hardware-groups/{nhg_id}/pmdata`) | GET | [metric collection](../modules/metric-collection.md) | PM; `metric_type` RADIO/CORE/EDGE/IXR; optional `aggr`. |
| `metric_apis[]` (`/network-hardware-groups/{nhg_id}/fmdata`) | GET | metric collection | FM; `alarm_type` ACTIVE/HISTORY; `metric_type` ALL. |
| `sim_apis[]` (`/network-hardware-groups/{nhg_id}/sims`) | GET | [SIM collection](../modules/sim-collection.md) | Page-number pagination. |
| `sim_apis[]` (`/account-sims`) | GET | SIM collection | Account-level SIM inventory. |
| `sim_apis[]` (`/access-point-sims`) | GET | SIM collection | Per `access_point_hw_id`; → `access_point_imsi_details`. |

ADTOKEN users add `user_info.org_uuid` and `user_info.account_uuid` query
parameters to every GET.

# PM/FM response envelope

```json
{
  "status": {"status_code": "SUCCESS", "status_description": {"description_code": "...", "description": "..."}},
  "total_num_records": 0,
  "num_of_records": 0,
  "next_record": 0,
  "search_after_key": "...",
  "data": [ { "pm_data_source": {"timestamp": "..."} } ]
}
```

FM records carry `fm_data.event_time` and `fm_data_source.metric_type`
instead. Pagination continues while `next_record > 0`, passing both `index`
and `search_after_key`.

# Error contract

Non-2xx responses are decoded as `{type, title, detail}` and surfaced as
`"<status>: <detail>"`. Two error texts are load-bearing: `"404: no records
found"` means empty (not failure), and any text containing `"500"` triggers
up to 3 immediate retries on the first page.

# Gotchas

- **ACTIVE FM ignores the time window by design.** The collector stopped
  sending `start_timestamp` / `end_timestamp` for ACTIVE alarms so the
  gateway returns every currently active alarm (`086a8ed`).
- **"No records" may be 200 or 404.** Both are handled as empty
  (`d3127cc`).
- **`aggr` applies to IXR, EDGE and CORE PM only** (`fb9917f`).

# Citations

1. `086a8ed` — removing start_time and end_time from fmdata ACTIVE api to fetch all active alarms.
2. `d3127cc` — Changes to support http ok response for no records found.
3. `fb9917f` — Adding aggregation parameter for IXR, EDGE and CORE pm api.
