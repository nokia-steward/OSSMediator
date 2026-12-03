---
type: Module
title: SIM collection
description: Polls the NDAC SIM inventory APIs — per-NHG SIMs, account SIMs and access-point SIMs — with page-number pagination and writes each page to disk.
resource: https://github.com/nokia/OSSMediator/blob/develop/OSSMediatorCollector/pkg/ndacapis/sim_apis.go
tags: [module, sims, inventory, polling, pagination]
timestamp: 2026-04-23T18:02:56+05:30
source_files:
  - OSSMediatorCollector/pkg/ndacapis/sim_apis.go
generated_by: catalogify/0.9.2
open_questions:
  - "callSimAPI recurses once per page with no depth limit and no retry; is the number of SIM pages per network bounded in practice?"
  - "Pagination stops only when total_pages == page_number exactly. What does the SIM API return for a network with zero SIMs (total_pages 0 with page_number 1 would never terminate)?"
  - "If access_point_imsi_details is not a JSON array (e.g. null), the type assertion panics in a ticker goroutine and crashes the process. Does the API guarantee an array?"
  - "Unlike metric collection, SIM collection has no activeAPIs guard or concurrency limit; can a slow SIM run overlap with its next tick, and is that acceptable?"
---

# Responsibilities

`sim_apis.go` runs one collection pass for a `(user, sim API)` pair on every
[ndacapis](ndacapis.md) tick. It decides the request shape **from the API
path**, then calls sequentially (no fan-out concurrency). Each page is
written to disk as its own file. There is no checkpointing: SIM data is a
full inventory snapshot each time.

| Path contains | Iterates over | Extra params |
| --- | --- | --- |
| `access-point-sims` | hardware IDs (`HwIDs` / `HwIDsABAC`) | `access_point_hw_id` |
| `{nhg_id}` | networks (`NhgIDs` / `NhgIDsABAC`) | path substitution |
| anything else (e.g. `/account-sims`) | once per user, or once per org/account for ABAC | — |

# Interfaces

| Symbol | Purpose |
| --- | --- |
| `fetchSimData(api, user, txnID, prettyResponse)` | Dispatch by path shape and auth type; holds `NhgMux.RLock` for the whole pass. |
| `callSimAPI(api, user, nhgID, orgUUID, accUUID, pageNo, txnID, prettyResponse)` | GET with `page.page_number`; writes `SimData`; recurses while `page_number < total_pages`. |
| `callAccessPointsSimAPI(api, user, hwID, orgUUID, accUUID, txnID, prettyResponse)` | GET per access point; writes `access_point_imsi_details`. |
| `SimAPIResponse` | Envelope: totals, `page_response`, `subsc`. |
| `PageResponse` / `PageDetails` | Page-number pagination metadata. |
| `SimData` | Subset written to disk. |

# Dependencies

- Fan-out targets from [network discovery](network-discovery.md).
- Session gating via `RefreshDone` / `IsSessionAlive` from
  [session management](session-management.md).
- `doRequest` / `checkStatusCode` and query-param constants from
  [ndacapis](ndacapis.md); output via `WriteResponse` in [utils](utils.md)
  (see [response files](../data/response-files.md)).
- External: `github.com/sirupsen/logrus`.

# Gotchas

- **Request shape is inferred from the URL string.** Adding a new SIM
  endpoint that happens to contain `access-point-sims` or `{nhg_id}` changes
  how it is called. Access-point SIMs were added as a special case
  (`ba77d08`).
- **ABAC users send org/account on every SIM call**, including the
  account-level API, which is iterated per org × account (`3713495`).
- **`IsSessionAlive` is checked before taking `NhgMux`**, the reverse of
  metric collection. A discovery cycle that marks the user inactive while
  this pass waits for the lock does not stop the pass. Session waits use
  `RefreshDone` since `ccb4828`.

# Citations

1. `ba77d08` — Adding support for access-point-sims api.
2. `3713495` — merging token based auth code.
3. `ccb4828` — 4.6.3 changes (`RefreshDone`).
