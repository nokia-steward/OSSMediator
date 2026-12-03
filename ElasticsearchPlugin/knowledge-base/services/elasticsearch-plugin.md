---
type: Service
title: ElasticsearchPlugin
description: Filesystem-to-OpenSearch bridge for OSSMediator PM/FM and inventory metrics.
resource: https://github.com/nokia/OSSMediator/blob/develop/ElasticsearchPlugin/cmd/main.go
tags: [service, cli, elasticsearch, opensearch]
timestamp: 2026-02-13T15:46:25+05:30
source_files:
  - ElasticsearchPlugin/cmd/main.go
  - ElasticsearchPlugin/Makefile
  - ElasticsearchPlugin/Dockerfile
generated_by: catalogify/0.9.2
open_questions:
  - "Is the 60-second HTTP timeout (defaultTimeout) a hard SLA for bulk push operations, or can it be overridden per deployment?"
  - "Who owns on-call escalation when bulk push retries exhaust and failedData grows unbounded?"
---

# Responsibilities

ElasticsearchPlugin is the deployable CLI binary (`elasticsearchplugin`). It boots logging, loads configuration, optionally bootstraps the OpenSearch cluster, watches collector output directories for new JSON files, and dispatches them to the [Elasticsearch integration package](../modules/pkg-elasticsearch.md). It also starts background retention and retry loops, then blocks until shutdown signals arrive.

Control flow is **event-driven with background workers**: the main goroutine sets up watchers and cleanup timers; file write events trigger concurrent `PushData` calls bounded by `max_concurrent_process`.

# Interfaces

| Symbol | Purpose |
| --- | --- |
| `main()` | Service entry: config load, watcher setup, background goroutines, shutdown hook |
| `parseFlags()` | CLI flags: `-conf_file`, `-log_dir`, `-log_level`, `-enable_console_log`, `-v` |
| `initLogger(logDir, logLevel)` | Configures logrus with lumberjack rotation to `ElasticsearchPlugin.log` |
| `shutdownHook()` | Waits for SIGINT/SIGTERM and exits cleanly |

### CLI flags

| Flag | Default | Description |
| --- | --- | --- |
| `-conf_file` | `../resources/conf.json` | Path to JSON configuration |
| `-log_dir` | `../log` | Directory for rotated log file |
| `-log_level` | `4` (INFO) | logrus level 0–5 |
| `-enable_console_log` | `false` | Log to stdout instead of file |
| `-v` | — | Print `appVersion` (set at link time via `-ldflags`) |

# Dependencies

| Dependency | Relationship |
| --- | --- |
| [Configuration package](../modules/pkg-config.md) | Calls `config.ReadConfig` at startup |
| [Elasticsearch integration](../modules/pkg-elasticsearch.md) | Cluster setup, mapping, push, retry, and OpenSearch cleanup |
| [Utilities package](../modules/pkg-util.md) | `AddWatcher`, `WatchEvents`, and local `CleanUp` per source subdir |
| [Plugin configuration](../operations/plugin-configuration.md) | Default config path `../resources/conf.json` |
| [Build pipeline](../operations/build-and-deploy.md) | Produces the `elasticsearchplugin` binary and zip package |

**External packages:** `github.com/sirupsen/logrus`, `gopkg.in/natefinch/lumberjack.v2`

Changes together with [OSSMediatorCollector](../../../OSSMediatorCollector/) in 82% of ElasticsearchPlugin commits (lift 3.3) — coordinated releases are expected when collector output paths or formats change.

# Gotchas

- **Startup replays existing files synchronously.** On boot, `processExistingFiles` pushes all files already present in `pmdata`/`fmdata` subdirectories. See [Utilities package](../modules/pkg-util.md) for concurrency and memory-leak constraints.
- **OpenSearch bootstrap is conditional.** `SetConfig` only runs when `initialize_cluster_setting` is true; otherwise cluster settings, index templates, and shard limits must be applied manually (`3022fec`).
- **Mapping migration is destructive.** `AddPMMapping` for `core-pm` and `ixr-pm` may reindex through a temp index and delete the original if long-type fields are detected — plan for downtime on large indices.
- **Graceful shutdown is minimal.** `shutdownHook` logs and calls `os.Exit(0)` without draining in-flight push goroutines or the failed-data retry queue.

# Key files

| File | Role |
| --- | --- |
| `cmd/main.go` | Entry point and orchestration |
| `Makefile` | Local and Docker build targets |
| `Dockerfile` | Multi-stage Alpine image with test-time OpenSearch |

# Citations

1. `dac3b28` — added `-v` version flag.
2. `3022fec` — gated `SetConfig` behind `initialize_cluster_setting`.
