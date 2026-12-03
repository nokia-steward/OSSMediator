---
type: Module
title: ndacapis package — scheduler and HTTP client
description: The core of the collector — builds the shared HTTP client (TLS, proxy, timeout), runs the per-user/per-API ticker scheduler aligned to 15-minute boundaries, and provides the common request/response helpers.
resource: https://github.com/nokia/OSSMediator/blob/develop/OSSMediatorCollector/pkg/ndacapis/apis_lib.go
tags: [module, scheduler, http-client, tls, proxy, concurrency]
timestamp: 2026-02-13T15:46:25+05:30
source_files:
  - OSSMediatorCollector/pkg/ndacapis/apis_lib.go
generated_by: catalogify/0.9.2
open_questions:
  - "Is the 15-minute alignment constant (`interval = 15`) tied to the NDAC PM granularity, and should APIs with 1- or 5-minute intervals also be aligned to it?"
  - "Tickers are never stopped and the scheduler cannot pick up new users or APIs without a restart; is hot-reload ever expected?"
  - "When proxy mode is CONFIG and url.Parse fails, the error is discarded and a nil proxy URL is used; is falling back to a direct connection acceptable, given the validator already checked the URL?"
---

# Responsibilities

`apis_lib.go` holds the package-wide plumbing for
[session management](session-management.md),
[network discovery](network-discovery.md),
[metric collection](metric-collection.md) and
[SIM collection](sim-collection.md). `CreateHTTPClient` builds the single
`*http.Client` used for every NDAC call. `StartDataCollection` is the
scheduler: it runs network discovery synchronously, waits for the next
aligned start time, then starts one ticker goroutine per user × API. The
helpers `doRequest` and `checkStatusCode` give every caller the same
HTTP-status, gzip and NDAC-status handling.

# Interfaces

| Symbol | Purpose |
| --- | --- |
| `CreateHTTPClient(certFile, skipTLS)` | Builds the shared client: insecure, system roots, or custom CA; applies proxy and `timeout` from config. |
| `StartDataCollection()` | Initial network discovery, aligned first run, then per-API tickers. Returns once tickers are started. |
| `triggerNetworkAPI(ticker, api, user, prettyResponse)` | Loop: NHG discovery then (if configured) GNG discovery on every tick. |
| `trigger(ticker, api, user, prettyResponse, method)` | Generic loop calling `fetchMetricsData` or `fetchSimData` on every tick. |
| `doRequest(request)` | Executes a request; non-2xx → error `"<status>: <detail>"`; transparently gunzips. |
| `checkStatusCode(status)` | Requires NDAC body `status.status_code == "SUCCESS"`. |
| `txnID` | Atomic counter; every scheduled call gets a fresh `tid` for log correlation. |
| `activeAPIs` / `mux` | Set of in-flight metric API keys; prevents overlapping runs of the same API. |

# Scheduling algorithm

```text
now   = current time
diff  = (now.minute mod 15) - delay
begin = now - diff minutes            # = last/next quarter-hour + delay
if now is after begin:
    begin += 15 min
    fire every metric & SIM API once immediately
sleep until begin
for each user, for each API:
    fire once, then every api.interval minutes
```

Network discovery is called **before** this, once per user, synchronously,
and then on its own `list_network_api.interval` ticker.

# Dependencies

- Reads `config.Conf` from [config](config.md) (users, APIs, proxy,
  timeout, delay, pretty_response).
- Uses [utils](utils.md) for `CurrentTime`.
- Dispatches to `getNhgDetails` / `getGngDetails`
  ([network discovery](network-discovery.md)), `fetchMetricsData`
  ([metric collection](metric-collection.md)) and `fetchSimData`
  ([SIM collection](sim-collection.md)) — all in the same Go package.
- External: `github.com/sirupsen/logrus`.

# Gotchas

- **NHG and GNG discovery must run in one loop, NHG first.** They used to be
  two independent tickers; running them concurrently delayed data
  collection, so 4.4 merged them into `triggerNetworkAPI` with a shared
  interval (`500a405`). GNG IDs are appended to the same `NhgIDs` list, so
  order matters.
- **The HTTP client is built from config, so it must be created after
  `ReadConfig`.** The hard-coded 120s timeout constant was removed in favour
  of `config.Conf.Timeout`, and proxy support was added to the transport
  (`c2598f1`).
- **One client for everything.** Changing TLS settings affects login,
  refresh and all data calls simultaneously; the alarm notifier uses its own
  separate client (see [alarm notifier](alarm-notifier.md)).
- **`max_concurrent_process` and `activeAPIs` arrived together** to stop a
  slow run of one API from piling up behind the next tick (`240767f`).

# Citations

1. `500a405` — Bug fix for concurrent nhg and gngn API call.
2. `c2598f1` — 4.6.2 changes (proxy, timeout).
3. `240767f` — Changes for concurrent API calls.
4. `fb9917f` — Adding aggregation parameter for IXR, EDGE and CORE pm api.
