---
type: Module
title: Network discovery (NHG, GNG, organisations and accounts)
description: Periodically resolves which networks each user may collect from — active NHGs and fully-activated GNGs, filtered by slice_ids — and, for ABAC users, the organisation/account context attached to each network.
resource: https://github.com/nokia/OSSMediator/blob/develop/OSSMediatorCollector/pkg/ndacapis/list_nhg_api.go
tags: [module, discovery, nhg, gng, mxie, abac, rbac, slices]
timestamp: 2026-04-23T18:02:56+05:30
source_files:
  - OSSMediatorCollector/pkg/ndacapis/list_nhg_api.go
  - OSSMediatorCollector/pkg/ndacapis/list_gng_api.go
  - OSSMediatorCollector/pkg/ndacapis/user_AG_mgmt_api.go
generated_by: catalogify/0.9.2
open_questions:
  - "For PASSWORD (RBAC) users, user.NhgIDs is appended to on every discovery cycle but never reset in production code (the reset disappeared with the 4.6.0 refactor). Is the list expected to grow with duplicate NHG IDs each interval, causing repeated PM/FM calls per NHG? Or is there a reset that this analysis missed?"
  - "An NHG is excluded if ANY of its clusters has a slice_id not in slice_ids. Is all-clusters-must-match the intended semantics, or should one matching cluster suffice?"
  - "getGngDetails sets IsSessionAlive from whether any networks were found, but only when gng_api is configured. Should a user with no networks also be marked inactive when gng_api is empty?"
---

# Responsibilities

These three files build the per-user list of networks that every data call
fans out over. `getNhgDetails` and `getGngDetails` are invoked by the
[ndacapis](ndacapis.md) scheduler once at startup and then on every
`list_network_api.interval` tick, always NHG first. RBAC users get a flat
list (`NhgIDs`, `HwIDs`); ABAC users get maps keyed by NHG / hardware ID
whose values carry the org/account identity needed as query parameters.
Each successful list response is also written to disk for the
[ElasticsearchPlugin](../data/response-files.md).

# Interfaces

| Symbol | Purpose |
| --- | --- |
| `getNhgDetails(api, user, txnID, prettyResponse)` | Dispatch to `listNhgRBAC` / `listNhgABAC`. |
| `listNhgRBAC(...)` | GET `nhg_api`; stores active NHGs and their hardware IDs under `NhgMux`. |
| `listNhgABAC(...)` | Orgs → accounts → GET `nhg_api` per account; resets and rebuilds the ABAC maps under `NhgMux`. |
| `storeUserNetworkInfoRBAC(nhgData, user)` | Keeps `ACTIVE` NHGs whose clusters all match `slice_ids`; collects hardware IDs. |
| `storeUserNetworkInfoABAC(nhgData, user, org, acc)` | Same filter, writing `NhgIDsABAC` / `HwIDsABAC` with org/account. |
| `getGngDetails(...)` | Dispatch to `listGngRBAC` / `listGngABAC`; then sets `IsSessionAlive` from whether any networks exist. |
| `storeUserGngRBAC(gngData, user)` / `storeUserGngABAC(...)` | Adds `FULLY_ACTIVATED` GNGs (MXIE networks) not already present, filtered by slice. |
| `fetchOrgUUID(...)` / `fetchAccUUID(...)` | ABAC POSTs to `userAG_apis` list endpoints. |
| `NetworkInfo` / `GngInfo` | Decoded subset of the NHG and GNG list responses. |
| `OrgUUIDResponse` / `AccUUIDResponse` | ABAC org and account list responses. |

# Data flow (ABAC)

```text
POST /organizations                       -> [org_uuid...]
  POST /organizations/{org_uuid}/accounts -> [account_uuid...]   (AccountIDsABAC)
    GET /network-hardware-groups?user_info.org_uuid=..&user_info.account_uuid=..
        -> NhgIDsABAC[nhg] = {org, acc};  HwIDsABAC[hw] = {org, acc}
    GET /generic-network-groups?...       -> NhgIDsABAC[gng] = {org, acc}
```

# Dependencies

- Mutates network state on `User` in [config](config.md) under `NhgMux`;
  consumed by [metric collection](metric-collection.md) and
  [SIM collection](sim-collection.md).
- Waits on `RefreshDone` from [session management](session-management.md).
- Uses `doRequest` / `checkStatusCode` / `orgIDQueryParam` /
  `accIDQueryParam` from [ndacapis](ndacapis.md); writes responses via
  [utils](utils.md) (`WriteResponse`).
- Endpoints are described in [NDAC API gateway](../apis/ndac-apigw.md).
- External: `github.com/sirupsen/logrus`.

# Gotchas

- **GNGs are stored as if they were NHGs.** MXIE networks from
  `/generic-network-groups` (added in `df612a9`) are appended into the same
  `NhgIDs` / `NhgIDsABAC` collections, so downstream PM/FM calls hit
  `/network-hardware-groups/{gng_id}/...`. GNG discovery must run after NHG
  discovery in the same cycle so ABAC maps (reset in `listNhgABAC`) are not
  wiped after GNGs were added (`500a405`).
- **Slice filtering moved from collection time to discovery time.** 4.6.0
  dropped the per-call slice check in metric collection and filters NHGs and
  GNGs here instead, against per-user `slice_ids` (`c083a71`). The same
  refactor merged the separate NHG / hardware-ID store functions and, as a
  side effect, left no reset of the RBAC `NhgIDs` slice (see open questions).
- **No networks ≠ hard failure.** 4.4 stopped marking a user's session dead
  inside the list functions when no NHG was found (`500a405`); only
  `getGngDetails` and ABAC org-lookup failures flip `IsSessionAlive` now.
- **Discovery waits for token refresh** via `RefreshDone` (`ccb4828`).

# Citations

1. `df612a9` — Adding list gng api support and all alarm dashboard.
2. `500a405` — Bug fix for concurrent nhg and gngn API call.
3. `c083a71` — 4.6.0 changes (slice filtering moved; store functions merged).
4. `ccb4828` — 4.6.3 changes (`RefreshDone`).
5. `3713495` — merging token based auth code (ABAC org/account flow).
