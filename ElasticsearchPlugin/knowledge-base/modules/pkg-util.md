---
type: Module
title: Utilities Package
description: fsnotify-based directory watching and local file retention cleanup.
resource: https://github.com/nokia/OSSMediator/blob/develop/ElasticsearchPlugin/pkg/util/file_watcher.go
tags: [module, fsnotify, filesystem, golang]
timestamp: 2026-02-13T15:46:25+05:30
source_files:
  - ElasticsearchPlugin/pkg/util/file_watcher.go
  - ElasticsearchPlugin/pkg/util/clean_up.go
generated_by: catalogify/0.9.2
open_questions:
  - "Should processExistingFiles use the same max_concurrent_process limit as WatchEvents, or is the /4 divisor intentional for startup burst control?"
  - "Does fsnotify Write-only filtering miss Create events on some filesystems (e.g. NFS, overlayfs)?"
---

# Responsibilities

The `util` package watches collector output subdirectories for file write events and triggers OpenSearch pushes. On startup it also replays any existing files in `pmdata` and `fmdata` directories. A separate cleanup module removes aged files from local collector directories on a timer, preventing disk exhaustion on long-running hosts.

# Interfaces

| Symbol | Purpose |
| --- | --- |
| `AddWatcher(conf) error` | Creates fsnotify watcher, validates source dirs, watches subdirs, replays existing PM/FM files |
| `WatchEvents(conf)` | Blocking event loop; dispatches `PushData` on Write events with concurrency limit |
| `add(sourceDir) error` | Registers a single directory with the watcher (unexported) |
| `processExistingFiles(directory, conf)` | Pushes all non-directory files in pmdata/fmdata on startup (unexported) |
| `CleanUp(cleanupDuration, path)` | Starts periodic goroutine to remove old files from `path` |
| `RemoveFiles(cleanupDuration, path)` | Deletes files whose mod time is older than `cleanupDuration` minutes |

# Dependencies

| Dependency | Relationship |
| --- | --- |
| [Configuration package](../modules/pkg-config.md) | Reads `SourceDirs`, `CleanupDuration`, `MaxConcurrentProcess` |
| [Elasticsearch integration](../modules/pkg-elasticsearch.md) | Calls `elasticsearch.PushData` for each file event |
| [ElasticsearchPlugin service](../services/elasticsearch-plugin.md) | Invokes `AddWatcher`, `WatchEvents`, and per-subdir `CleanUp` |

**External packages:** `github.com/fsnotify/fsnotify`, `github.com/sirupsen/logrus`

Changes together with [Elasticsearch integration](../modules/pkg-elasticsearch.md) in commit `6825683` — concurrent file read memory leak fix touched both packages.

# Gotchas

- **Only `fsnotify.Write` events trigger push.** File creation via rename-then-write may depend on the final Write event; Create-only events are ignored.
- **Startup replay is synchronous per file.** `processExistingFiles` no longer spawns a goroutine per file (`6825683`); concurrency is limited to `ceil(max_concurrent_process/4)` via a buffered channel.
- **Watcher covers immediate subdirectories only.** `AddWatcher` iterates `sourceDir/<subdir>` — it does not recursively watch nested paths beyond one level.
- **Local cleanup uses mod time, not content age.** `RemoveFiles` compares `fileInfo.ModTime()` against `now - cleanupDuration`; rapidly touched files survive longer.
- **Empty source_dirs fail fast.** An empty string in `source_dirs` returns an error at watcher setup; a missing directory also fails startup.

# Key files

| File | Role |
| --- | --- |
| `file_watcher.go` | fsnotify setup, event loop, startup replay |
| `clean_up.go` | Local filesystem retention |

# Citations

1. `6825683` — removed goroutine-per-file in `processExistingFiles` to fix memory leak during concurrent file read.
2. `240767f` — added concurrency channel to `WatchEvents` and `processExistingFiles`.
