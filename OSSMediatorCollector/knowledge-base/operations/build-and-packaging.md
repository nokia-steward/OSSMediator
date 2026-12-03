---
type: Pipeline
title: Build, test and packaging
description: How the collector and storesecret binaries are built, tested, versioned and packaged — Makefile targets, the two-stage Docker build, Sonar settings and Go module layout.
resource: https://github.com/nokia/OSSMediator/blob/develop/OSSMediatorCollector/Makefile
tags: [pipeline, build, docker, makefile, sonar, packaging, release]
timestamp: 2026-08-11T11:08:04+05:30
source_files:
  - OSSMediatorCollector/Makefile
  - OSSMediatorCollector/Dockerfile
  - OSSMediatorCollector/sonar-project.properties
  - OSSMediatorCollector/go.mod
  - OSSMediatorCollector/storesecret/go.mod
generated_by: catalogify/0.9.2
open_questions:
  - "`make test` swallows test failures (`|| echo ...`), so the Docker build succeeds even when unit tests fail. Is CI expected to read unittest-result.xml to gate releases?"
  - "Which CI system currently runs these targets and uploads to Sonar? The repo root has a legacy .travis.yml, but nothing in OSSMediatorCollector references a current pipeline."
  - "The runtime image symlinks musl as /lib64/ld-linux-x86-64.so.2 even though binaries are built with CGO_ENABLED=0; is that link still needed?"
---

# Purpose

The collector is always built **inside Docker** so the Go toolchain version
is pinned by the image, not the developer's machine. The image is then used
as a binary carrier: `make all` copies `bin/collector` and
`bin/storesecret` back out to the host, and `make build_package` zips them
with `resources/`.

# Makefile targets

| Target | What it does |
| --- | --- |
| `all` | `clean` → `docker_build_all` → `copy_binary`. |
| `docker_build_all` | `docker build` running `make build test build_storesecret` inside the builder stage. |
| `docker_build` | Same but skips tests (`BUILD_CMD="build build_storesecret"`). |
| `copy_binary` | `docker create` + `docker cp /collector/bin/.` to `./bin`. |
| `build` | `CGO_ENABLED=0 go build -ldflags "-X main.appVersion=$(VERSION)"` → `bin/collector`; `go vet` → `lint-report.xml`. |
| `build_storesecret` | Builds the separate `storesecret` module → `bin/storesecret`. |
| `build_package` | `package/OSSMediatorCollector-$(VERSION).zip` containing `bin/` and `resources/`. |
| `test` | `go test ./... -coverprofile` piped through `go-junit-report` → `unittest-result.xml`; prints coverage. |
| `clean` | Removes `bin/`, `package/`, `VERSION`. |

`VERSION` comes from the repository-root `VERSION` file (`../VERSION`) and is
passed to Docker as a build arg.

# Docker image

| Stage | Base | Notes |
| --- | --- | --- |
| builder | `golang:1.26.5` | Installs `go-junit-report`; runs `make $BUILD_CMD VERSION=$VERSION`. |
| runtime | `alpine:3.24.1` | Copies `bin/`; `WORKDIR /collector/bin`; `ENTRYPOINT ["./collector"]`. |

`WORKDIR /collector/bin` matters: the collector resolves `.secret/`,
`./checkpoints` and `../resources/` relative to it (see
[architecture overview](../architecture/overview.md)).

# Go modules

| Module | Path | Direct dependencies |
| --- | --- | --- |
| `collector` | `go.mod` | `golang-jwt/jwt/v5`, `sirupsen/logrus`, `natefinch/lumberjack.v2`, `yaml.v3`, `stretchr/testify` (tests). Pins `golang.org/x/sys` via `replace`. |
| `storesecret` | `storesecret/go.mod` | `golang.org/x/term`. |

# Quality gates

`sonar-project.properties` reports `go vet` output and `coverage.out`, and
**excludes** `cmd/collector*.go`, `pkg/notifier/alarm_notifier.go` and
`storesecret/storesecret.go` from analysis.

# Gotchas

- **The version is injected, not committed.** `appVersion` is set by
  `-ldflags -X`. The root `VERSION` file used to be copied into the build
  context; it is now passed as `--build-arg VERSION` and forwarded to `make`
  (`996b916`). Building inside Docker without that arg yields the fallback
  `1.1`. A plain `go build` yields an empty `-v` output.
- **Go and Alpine versions are bumped every release as security updates.**
  Most Dockerfile churn is base-image and toolchain bumps (`23ca246`,
  `e8a0ff0`). The `collector` and `storesecret` modules must be bumped
  together.
- **Binaries are copied out of the runtime image, not the builder.**
  `eca5150` introduced the `BUILD_CMD` argument (tested vs. untested
  builds), the `copy_binary` target, and copying the whole `bin/` directory
  into the runtime image. Anything that must ship (e.g. `storesecret`) has
  to land in the builder's `bin/`.

# Dependencies

- Builds the [collector](../services/collector.md) and
  [storesecret](../services/storesecret.md) binaries.
- Packages [collector configuration](collector-config.md) and
  [alarm notifier configuration](alarm-notifier-config.md) templates from
  `resources/`.

# Citations

1. `996b916` — Changes to accept version from arguments.
2. `23ca246` — Security update.
3. `e8a0ff0` — Updating base images.
4. `eca5150` — Adding aggregation parameter on EDGE, CORE and IXR dashboard and docker build improvement.
5. `7604362` — sonar file update.
