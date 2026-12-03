---
type: Data Model
title: Checkpoint files
description: Per-user, per-API, per-network files under ./checkpoints holding the last received PM/FM event time, used as the start_timestamp of the next request so collection resumes without gaps after a restart.
resource: https://github.com/nokia/OSSMediator/blob/develop/OSSMediatorCollector/pkg/utils/file_utils.go
tags: [data, checkpoints, state, resume]
timestamp: 2024-10-22T13:04:48+05:30
source_files:
  - OSSMediatorCollector/pkg/utils/file_utils.go
  - OSSMediatorCollector/pkg/utils/utils.go
generated_by: catalogify/0.9.2
open_questions:
  - "Is there a maximum catch-up window? After a long outage, the next request spans from the old checkpoint to now in one call. Does NDAC cap how far back start_timestamp may go?"
  - "Checkpoints for NHGs that are no longer active are never cleaned up; is that acceptable?"
  - "ACTIVE FM calls ignore the window but still update their checkpoint; is that file used by anything?"
---

# Purpose

Checkpoints make PM/FM collection **resumable**. After each successful
PM/FM page, the collector records the newest event time it has seen. The
next window starts from it, truncated to the API's interval bucket. This
holds even if the collector was down for hours.

# Schema

Location: `./checkpoints/` relative to the collector's working directory
(created at startup by the [collector](../services/collector.md)).

File name:

```text
<basename(api)>[_<metric_type>][_<type>]_<email>[_<nhg_id>]
```

for example `pmdata_RADIO_<email>_<nhg>` or `fmdata_ALL_HISTORY_<email>_<nhg>`.

Content: a single RFC 3339 timestamp, truncated to the minute, with no
newline. Example shape: `2026-01-01T10:15:00Z`.

| Source field per record | API |
| --- | --- |
| `pm_data_source.timestamp` | `pmdata` |
| `fm_data.event_time` | `fmdata` |

# Lifecycle

1. `GetTimeInterval` in [utils](../modules/utils.md) reads the checkpoint
   (`getLastReceivedDataTime`). If it is missing, the window is the previous
   interval bucket.
2. After each non-empty page, `StoreLastReceivedDataTime` takes the max of
   all parseable event times in the page plus the existing checkpoint, and
   overwrites the file.
3. FM `HISTORY` with `sync_duration` re-reads at least that many trailing
   minutes, even when the checkpoint is more recent.

# Relationships

- Written and read only by [utils](../modules/utils.md), on behalf of
  [metric collection](../modules/metric-collection.md).
- Keyed by user email, so two users with access to the same NHG keep
  independent checkpoints.

# Behaviour notes

These are read from the current code; git history does not record why they
were chosen.

- **The checkpoint advances per page, before the call finishes.** If
  pagination fails, [metric collection](../modules/metric-collection.md)
  repeats the call with its original window, so that run loses no data. The
  next scheduled run, however, starts from the advanced checkpoint.
- **The checkpoint never moves backwards.** The previous value is always
  included in the max, so late data with older timestamps does not rewind
  it. FM HISTORY relies on `sync_duration` to pick up late updates instead.
- **The checkpoint key includes the email.** Renaming a user's `email_id`
  in `conf.json` silently resets that user's checkpoints, and the next run
  falls back to the previous interval bucket only.
