---
type: Configuration
title: Alarm notifier configuration (resources/alarm_notifier.yaml)
description: Optional YAML that enables webhook alarm notifications — webhook URL, severity threshold or per-domain filters, re-notify interval, grouping, clear-event handling and message format.
resource: https://github.com/nokia/OSSMediator/blob/develop/OSSMediatorCollector/resources/alarm_notifier.yaml
tags: [configuration, alarms, webhook, yaml, operations]
timestamp: 2026-04-23T18:02:56+05:30
source_files:
  - OSSMediatorCollector/resources/alarm_notifier.yaml
  - OSSMediatorCollector/pkg/notifier/alarm_notifier.go
generated_by: catalogify/0.9.2
open_questions:
  - "The shipped alarm_notifier.yaml contains placeholders, and its message_format placeholder fails validation, so notifications stay disabled (with an error logged per FM page) until the file is edited or removed. Is shipping it in resources/ intended?"
---

# Purpose

Alarm notification is **off unless the file exists** at
`../resources/alarm_notifier.yaml`, relative to the collector's working
directory. The [alarm notifier](../modules/alarm-notifier.md) re-reads it on
every FM page, so edits take effect without a restart.

# Schema

| Key | Type | Meaning |
| --- | --- | --- |
| `webhook_url` | string | POST target (MS Teams incoming webhook or any JSON receiver). Treat as a secret. |
| `severity_threshold` | string | `""`/`NONE` = use filters; otherwise `WARNING`/`MINOR`/`MAJOR`/`CRITICAL` minimum, overriding all filters. |
| `radio_alarm_filters[]` | list | `specific_problem` (or `*`), optional `fault_ids[]` matched against the second `;`-separated part of `additional_text`. |
| `dac_alarm_filters[]` | list | `alarm_id` (or `*`). |
| `core_alarm_filters[]` | list | `alarm_id` (or `*`). |
| `alarm_sync_duration` | int (min) | Window during which an already-notified alarm is not re-sent. |
| `group_events` | bool | One message per FM page instead of one per alarm. |
| `notify_clear_event` | bool | Also notify for HISTORY (clear) events. |
| `message_format` | string | Must be exactly `ms_teams` or `json`. |

# Payload shapes

- `ms_teams`: `{"text": "<markdown>", "textFormat": "markdown"}`, headed by
  the NHG alias (or ID) of the first alarm.
- `json`: `{"text": [ {"fm_data": {...}, "fm_data_source": {...}}, ... ]}`.

# Gotchas

- **The `json` format's `text` is an array of objects, not a string**
  (`522e89f`). Receivers built for the older stringified form must be
  updated.
- **Domain filters key off each alarm's own `metric_type`** (RADIO / DAC /
  CORE). This is what makes filters work with the 4.6 `ALL` FM call
  (`ccb4828`). Alarms of other domains are only notified through
  `severity_threshold`.

# Citations

1. `522e89f` — Changing alarm notifier encoding for json format.
2. `ccb4828` — 4.6.3 changes.
