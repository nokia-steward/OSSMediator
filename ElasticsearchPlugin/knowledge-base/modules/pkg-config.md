---
type: Module
title: Configuration Package
description: Loads and validates conf.json settings including OpenSearch credentials and concurrency limits.
resource: https://github.com/nokia/OSSMediator/blob/develop/ElasticsearchPlugin/pkg/config/config.go
tags: [module, config, golang]
timestamp: 2026-05-27T10:48:43+05:30
source_files:
  - ElasticsearchPlugin/pkg/config/config.go
generated_by: catalogify/0.9.2
open_questions:
  - "Is base64-encoded password in conf.json a deployment requirement or a legacy convention — are plaintext passwords ever accepted?"
  - "What is the maximum supported value for max_concurrent_process before OpenSearch or the host becomes unstable?"
---

# Responsibilities

The `config` package unmarshals `conf.json` into typed Go structs, trims whitespace from paths and credentials, validates the OpenSearch URL, decodes base64-encoded passwords, and applies defaults for concurrency. It is called once at startup by the [ElasticsearchPlugin service](../services/elasticsearch-plugin.md) and its output is passed to all downstream packages.

# Interfaces

| Symbol | Purpose |
| --- | --- |
| `Config` | Top-level config: `SourceDirs`, `CleanupDuration`, `ElasticsearchConf`, `MaxConcurrentProcess` |
| `ElasticsearchConf` | OpenSearch connection URL, credentials, retention, cluster bootstrap flags |
| `ReadConfig(confFile string) (Config, error)` | Load, validate, and normalize configuration from a JSON file |
| `isURLValid(elkURL string) bool` | Validates URL via `url.ParseRequestURI` (unexported) |

# Schema

```go
type Config struct {
    SourceDirs           []string
    CleanupDuration      int               // minutes; local file retention
    ElasticsearchConf    ElasticsearchConf
    MaxConcurrentProcess int               // defaults to 1 if <= 0
}

type ElasticsearchConf struct {
    URL                      string
    User                     string
    Password                 string        // base64-encoded in file, decoded at load
    DataRetentionDuration    int           // days; 0 disables OpenSearch cleanup
    InitializeClusterSetting bool
    MaxShardsPerNode         int
}
```

See [Plugin configuration](../operations/plugin-configuration.md) for field semantics and deployment guidance.

# Dependencies

| Dependency | Relationship |
| --- | --- |
| [Plugin configuration](../operations/plugin-configuration.md) | Defines the JSON schema this package parses |
| [Elasticsearch integration](../modules/pkg-elasticsearch.md) | Consumes `ElasticsearchConf` for all HTTP calls |
| [Utilities package](../modules/pkg-util.md) | Consumes full `Config` for watcher paths and cleanup duration |

**External packages:** `github.com/sirupsen/logrus` (info log on successful read)

# Gotchas

- **Password must be base64-encoded in the file.** `ReadConfig` calls `base64.StdEncoding.DecodeString`; invalid encoding fails startup with an error that includes the raw password value in the message — avoid logging config load failures in shared systems (`c1a4963`).
- **`MaxConcurrentProcess` defaults to 1.** Values `<= 0` are silently replaced; there is no upper-bound validation despite README guidance for large networks (up to 200) (`240767f`).
- **URL validation is syntactic only.** `isURLValid` checks parseability, not reachability — OpenSearch availability is handled later by `waitForElasticsearch` (`c1a4963`).

# Citations

1. `240767f` — added `MaxConcurrentProcess` with default 1 for concurrent bulk push.
2. `3022fec` — added `InitializeClusterSetting` to `ElasticsearchConf`.
3. `8d6fda7` — 4.5 release config shape changes.
