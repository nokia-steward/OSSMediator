---
type: Module
title: utils package
description: File-system helpers shared by the collector — response file writing, per-API checkpoint read/write, the PM/FM time-window calculation, and decoding of stored secrets.
resource: https://github.com/nokia/OSSMediator/blob/develop/OSSMediatorCollector/pkg/utils/file_utils.go
tags: [module, filesystem, checkpoints, time-window, secrets]
timestamp: 2024-10-22T13:04:48+05:30
source_files:
  - OSSMediatorCollector/pkg/utils/file_utils.go
  - OSSMediatorCollector/pkg/utils/utils.go
generated_by: catalogify/0.9.2
open_questions:
  - "StoreLastReceivedDataTime indexes eventTimes[len-1]; if no event time in a page parses and there is no previous checkpoint, it panics. Can NDAC return PM/FM records without a parseable timestamp/event_time?"
  - "The event-time layout is \"2006-01-02T15:04:05Z07:00:00\" (an extra seconds component on the zone offset). Which NDAC or vendor timestamp format does this match, and does plain RFC 3339 also parse with it?"
  - "WriteResponse ignores the error from os.OpenFile, so a failed open surfaces only as an encode error on a nil file. Is that acceptable?"
---

# Responsibilities

`pkg/utils` holds the stateless helpers the
[ndacapis](ndacapis.md) collectors use for everything on disk. It writes
each API response to a uniquely named JSON file under the user's
`response_dest`. It persists the latest event time seen per
`(API, metric type, type, user, network)` as a checkpoint and turns it into
the next request's time window. It also decodes the base64 credentials
written by [storesecret](../services/storesecret.md). `CurrentTime` is a
variable so tests can stub the clock.

# Interfaces

| Symbol | Purpose |
| --- | --- |
| `CurrentTime` | `time.Now`, overridable in tests. |
| `CreateResponseDirectory(basePath, api)` | `mkdir -p <response_dest>/<basename(api)>`; fatal on error. |
| `WriteResponse(user, api, data, id, txnID, prettyResponse)` | Encodes `data` as JSON into a collision-free file name (see [response files](../data/response-files.md)). |
| `GetTimeInterval(user, api, nhgID)` | Computes `start_timestamp` / `end_timestamp` for PM/FM calls. |
| `StoreLastReceivedDataTime(user, data, api, nhgID, txnID)` | Writes the max event time of a page (and the previous checkpoint) to the checkpoint file. |
| `getLastReceivedDataTime(user, api, nhgID)` | Reads the checkpoint, or `""`. |
| `ReadPassword(email)` | Decodes `.secret/.<email>` (single base64 value). |
| `ReadSessionToken(email)` | Decodes `.secret/.<email>` as `base64(access)\nbase64(refresh)`. |

# Time window algorithm (`GetTimeInterval`)

```text
now'   = now - 10s
end    = start of the current api.interval bucket
start  = checkpoint (if any) else end - api.interval
start  = truncate(start, api.interval)
if sync_duration > 0 and (end - start) < sync_duration:
    start = end - sync_duration          # re-read a trailing window (FM HISTORY)
```

So a collector that was down resumes from its checkpoint and catches up in
one (paginated) request. FM HISTORY with `sync_duration: 15` always
re-reads at least the last 15 minutes to pick up late-arriving alarm
updates.

# Dependencies

- Reads `User` and `APIConf` from [config](config.md).
- Called by [collector](../services/collector.md),
  [session management](session-management.md),
  [network discovery](network-discovery.md),
  [metric collection](metric-collection.md) and
  [SIM collection](sim-collection.md).
- Defines the on-disk contracts [response files](../data/response-files.md),
  [checkpoint files](../data/checkpoint-files.md) and reads
  [secret files](../data/secret-files.md).
- External: `github.com/sirupsen/logrus`.

# Gotchas

- **The network ID must be part of PM/FM file names.** The NHG ID suffix
  was added in the same change that fixed data loss when APIs were called
  by multiple users (`c968ea5`). Without it, per-network results written in
  the same second share a name.
- **Never overwrite a response file.** File names only have one-second
  resolution, so `WriteResponse` appends `_1`, `_2`, … when the name is
  already taken. With concurrent per-network fan-out (`240767f`), same-second
  writes for one API are routine, so do not remove the counter loop.
- **`pretty_response` only changes indentation** of the written JSON, not
  its content (`50a2ce4`).
- **Token secrets are two lines; password secrets are one.** Mixing them up
  (e.g. switching a user's `auth_type` without re-running storesecret)
  fails at startup (`3713495`).

# Citations

1. `c968ea5` — fix for radio alarm and multi users apis (NHG ID in file name).
2. `240767f` — Changes for concurrent API calls.
3. `50a2ce4` — Adding pretty_response option in OSSMediatorCollector.
4. `3713495` — merging token based auth code (`ReadSessionToken`).
