---
type: Module
title: Alarm notifier
description: Optional webhook alerting on FM data — filters alarms by severity threshold or per-domain rules, de-duplicates within alarm_sync_duration, and posts MS Teams markdown or JSON payloads.
resource: https://github.com/nokia/OSSMediator/blob/develop/OSSMediatorCollector/pkg/notifier/alarm_notifier.go
tags: [module, alarms, fm, webhook, ms-teams, notification]
timestamp: 2026-04-23T18:02:56+05:30
source_files:
  - OSSMediatorCollector/pkg/notifier/alarm_notifier.go
generated_by: catalogify/0.9.2
open_questions:
  - "The webhook client always uses InsecureSkipVerify and http.ProxyFromEnvironment, ignoring -cert_file, -skip_tls and the proxy config. Is that intentional?"
  - "checkRadioAlarmFilter indexes strings.Split(additionalText, \";\")[1]; an additional_text with no ';' panics in the notifier goroutine and crashes the collector. Is the 'text;faultId' format guaranteed by NDAC?"
  - "Alarms with metric_type other than RADIO, DAC or CORE (e.g. IXR, APPLICATION) can only be notified via severity_threshold, because the per-domain filters ignore them. Is that the intended product behaviour?"
  - "notifiedAlarms is keyed on event_time; is a cleared (HISTORY) event for an alarm expected to share or differ from its raise key?"
  - "This package is excluded from Sonar coverage; is there a reason it is not unit-tested?"
---

# Responsibilities

`pkg/notifier` is invoked by [metric collection](metric-collection.md) for
every non-empty FM page, in its own goroutine. On each call it checks whether
`../resources/alarm_notifier.yaml` exists, re-reads and validates it, and
filters the page's alarms. It drops alarms already notified within
`alarm_sync_duration`, then posts either one message per alarm or one
grouped message to `webhook_url`. Failures are logged and dropped; nothing
is retried.

# Interfaces

| Symbol | Purpose |
| --- | --- |
| `RaiseAlarmNotification(txnID, fmData, eventType)` | Entry point; `eventType` is the FM `type` (`ACTIVE` / `HISTORY`). |
| `readAlarmNotifierConfig(txnID)` | Loads YAML into `alarmNotifier`; requires `message_format` ∈ `ms_teams`, `json`. |
| `getAlarmDetails(txnID, fmData)` | Applies filters + de-dup; returns alarms to send. |
| `checkSeverity(severity)` | `WARNING < MINOR < MAJOR < CRITICAL` threshold comparison. |
| `checkRadioAlarmFilter(...)` / `checkSpecificProblem(...)` | RADIO: `specific_problem` (or `*`), optionally narrowed by fault IDs parsed from `additional_text`. |
| `checkAlarmIDFilter(alarmID, filters)` | DAC / CORE: `alarm_identifier` match or `*`. |
| `getAlarmUniqueID(alarm, metricType)` | De-dup key per domain (includes `event_time`). |
| `removeOldRaisedAlarms()` | Evicts de-dup entries older than `alarm_sync_duration`. |
| `formMSTeamsMessage(...)` / `formJSONMessage(...)` | Payload builders. |
| `pushToWebHook(txnID, message)` | POST with a dedicated 60s client. |
| `AlarmNotifier`, `RadioAlarmFilters`, `AlarmIDFilters` | YAML config types. |
| `FMSource` | Decoded `fm_data` + `fm_data_source` of one alarm. |
| `TeamsMessage` / `RaisedNotification` | Teams payload and de-dup record. |

# Filter precedence

1. If `eventType == HISTORY` and `notify_clear_event` is false → stop.
2. If `severity_threshold` is set (not `""` / `NONE`) → **only** severity
   decides, for every domain.
3. Otherwise by `fm_data_source.metric_type`: RADIO → radio filters; DAC →
   `dac_alarm_filters`; CORE → `core_alarm_filters`; anything else is not
   notified.

# Dependencies

- No internal imports. It is imported only by
  [metric collection](metric-collection.md).
- Configured by [alarm notifier configuration](../operations/alarm-notifier-config.md).
- External: `github.com/sirupsen/logrus`, `gopkg.in/yaml.v3`.

# Gotchas

- **The domain comes from each alarm, not from the API config.** Since
  4.6.0 the collector calls FM once with `metric_type: ALL`. 4.6.3 dropped
  the `metricType` parameter and reads `fm_data_source.metric_type` per
  alarm, so mixed pages can be filtered correctly (`ccb4828`).
- **The JSON message format changed shape.** `message_format: json` now
  posts `{"text": [ <alarm objects> ]}`. It used to post a Teams-style
  `{"text": "<stringified JSON>"}` (`522e89f`). Webhook receivers written
  against the old format break.
- **`*` wildcards enable all alarms in a domain** (introduced with the 4.2
  all-alarms work, `df612a9`).
- **Config is hot-reloaded on every FM page.** Creating or deleting
  `alarm_notifier.yaml` enables or disables notifications without a
  restart. The path is relative to the working directory.
- **De-dup state is in memory only**, guarded by a mutex added for
  concurrent API calls (`240767f`). A restart re-notifies every
  still-active alarm.

# Citations

1. `ccb4828` — 4.6.3 changes (per-alarm `metric_type`).
2. `522e89f` — Changing alarm notifier encoding for json format.
3. `df612a9` — Adding list gng api support and all alarm dashboard (wildcard filters).
4. `240767f` — Changes for concurrent API calls.
