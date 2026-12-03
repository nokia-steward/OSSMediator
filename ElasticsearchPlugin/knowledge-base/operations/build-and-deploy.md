---
type: Pipeline
title: Build and Deployment Pipeline
description: Docker multi-stage build, OpenSearch-backed unit tests, and zip packaging.
resource: https://github.com/nokia/OSSMediator/blob/develop/ElasticsearchPlugin/Dockerfile
tags: [pipeline, docker, build, ci]
timestamp: 2026-08-11T11:08:04+05:30
source_files:
  - ElasticsearchPlugin/Dockerfile
  - ElasticsearchPlugin/Makefile
generated_by: catalogify/0.9.2
open_questions:
  - "Is the Docker-based build the only supported path for release artifacts, or is bare-metal go build acceptable for production?"
  - "Are unit tests against OpenSearch 2.19.0 representative of all supported OpenSearch versions in the field?"
---

# Build and Deployment Pipeline

ElasticsearchPlugin builds as a static Go binary (`CGO_ENABLED=0`) packaged into `ElasticsearchPlugin-<VERSION>.zip`. The primary build path is **Docker multi-stage**: a golang builder image compiles and tests against a bundled OpenSearch 2.19.0 instance, then an Alpine runtime image holds only the binary.

# Responsibilities

The pipeline produces:

1. `bin/elasticsearchplugin` — CLI binary with embedded version via `-ldflags`
2. `package/ElasticsearchPlugin-<VERSION>.zip` — distributable with binary and `resources/conf.json`
3. `elasticsearchplugin:<VERSION>` — Docker image for containerized deployment

# Interfaces

## Makefile targets

| Target | Purpose |
| --- | --- |
| `all` | `clean` → `docker_build_all` → `copy_binary` |
| `docker_build_all` | Docker build with `BUILD_CMD="build test"` (compile + unit tests) |
| `docker_build` | Docker build with `BUILD_CMD="build"` (compile only) |
| `copy_binary` | Extract binary from Docker image to local `bin/` |
| `build` | Direct `go build` (used inside Docker builder stage) |
| `build_package` | Assemble zip from `bin/` and `resources/` |
| `test` | Start OpenSearch on port 9299, run `go test ./...` with coverage |
| `clean` | Remove `bin/`, `package/`, `VERSION` |

Version is read from `../VERSION` at repo root.

## Dockerfile stages

| Stage | Base | Output |
| --- | --- | --- |
| `builder` | `golang:1.26.5` | Compiled binary; optional OpenSearch 2.19.0 for tests |
| runtime | `alpine:3.24.1` | `/plugin/bin/elasticsearchplugin` |

Build args: `BUILD_CMD` (default `"build test"`), `VERSION` (default `"1.1"`).

# Dependencies

| Dependency | Relationship |
| --- | --- |
| [ElasticsearchPlugin service](../services/elasticsearch-plugin.md) | Binary produced by this pipeline |
| [Plugin configuration](plugin-configuration.md) | `resources/conf.json` bundled into zip |
| Repo root `VERSION` | Version string for image tag and ldflags |

**External:** OpenSearch 2.19.0 (test only), `github.com/jstemmer/go-junit-report` (test reporting)

# Gotchas

- **Tests require Linux + OpenSearch.** The `test` target downloads and starts OpenSearch 2.19.0 on ports 9299/9399 as user `opensearch` — this only runs inside the builder Docker stage, not on Windows hosts (`f375e63`).
- **VERSION comes from parent directory.** `Makefile` reads `../VERSION`; building from only the ElasticsearchPlugin subtree without the repo root VERSION file fails (`00a4b54`).
- **Docker build uses `--network host`.** Required for OpenSearch download and test connectivity during image build (`f375e63`).
- **Alpine musl compatibility.** Runtime stage creates `/lib64/ld-linux-x86-64.so.2` symlink for the static binary (`00a4b54`).
- **Sonar integration.** `sonar-project.properties` exists for static analysis but is not part of the Makefile pipeline.

# Examples

```bash
# Full build with tests (from ElasticsearchPlugin/)
make all

# Package only (after binary exists)
make build_package

# Run container
docker run elasticsearchplugin:<VERSION> -conf_file /path/to/conf.json
```

# Citations

1. `00a4b54` — dockerization changes for mediator components.
2. `f375e63` — mediator dockerization changes (initial Docker workflow).
