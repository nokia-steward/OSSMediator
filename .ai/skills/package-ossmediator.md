# Skill: Package OSSMediator

## Purpose
Build open-source OSSMediator deliverables: Docker-built Go binaries for
OSSMediatorCollector (and storesecret) and ElasticsearchPlugin, zip each component,
then assemble the MediatorSetup **OSS_Package** archive named from the root
`VERSION` file.

This skill does not bump version pins or edit dashboards — use
`update-ossmediator-versions.md` for that. Do not cut a git tag unless the user
asks separately.

## Trigger Phrases
- "package OSSMediator"
- "build OSSMediator package"
- "create OSS package"
- "run OSSMediator packaging"
- "build MediatorSetup OSS_Package zip"
- "make docker_build and build_package"

## Owner / Script
- Script: none. Run repo `Makefile` targets and `zip` as below.
- Docs: `OSSMediatorCollector/README.md`, `ElasticsearchPlugin/README.md`, `MediatorSetup/README.md`

## Inputs
| Param | Description | Default |
|---|---|---|
| VERSION | Taken from repository root `VERSION` file | required — read at runtime |
| Restore `alarm_notifier.yaml` | Move `alarm_notifier.yaml_bkp` back after packaging | yes |

## Environment
- **bash** and **make** (Git Bash on Windows is supported; see root `Makefile` `SHELL := /bin/bash`).
- **Docker** running and able to build `ossmediatorcollector` and `elasticsearchplugin` images.
- **zip** on `PATH`.
- Repository root checked out with `OSSMediatorCollector/`, `ElasticsearchPlugin/`, `MediatorSetup/`, and `VERSION`.

## Prechecks
1. Read `VERSION` at the repository root (used in zip names and Makefiles).
2. Confirm Docker responds: `docker info` succeeds.
3. Confirm `OSSMediatorCollector/resources/alarm_notifier.yaml` exists before step 2 (unless a prior run left only `alarm_notifier.yaml_bkp` — restore first).

## Steps
Run from the **repository root** unless a step says otherwise.

1. **Docker build and copy binaries** (collector, storesecret, plugin):

```bash
make docker_build
```

   This runs `docker_build` and `copy_binary` in both components and copies
   `storesecret` into `MediatorSetup/`.

2. **OSSMediatorCollector package** — exclude subscription alarm notifier config from the shipped `resources/` tree:

```bash
cd OSSMediatorCollector
mv resources/alarm_notifier.yaml resources/alarm_notifier.yaml_bkp
make build_package
cd ..
```

3. **ElasticsearchPlugin package**:

```bash
cd ElasticsearchPlugin
make build_package
cd ..
```

4. **Stage component zips in MediatorSetup**:

```bash
VERSION="$(cat VERSION)"
cp "OSSMediatorCollector/package/OSSMediatorCollector-${VERSION}.zip" MediatorSetup/
cp "ElasticsearchPlugin/package/ElasticsearchPlugin-${VERSION}.zip" MediatorSetup/
```

5. **Create the MediatorSetup OSS package** (from inside `MediatorSetup/`):

```bash
cd MediatorSetup
VERSION="$(cat ../VERSION)"
rm -f "OSS_Package-${VERSION}.zip"
zip -r "OSS_Package-${VERSION}.zip" * \
  -x "OSS_Package-*.zip" "es_data/*" "grafana_storage/*"
cd ..
```

   Adjust `-x` patterns if local data directories exist and must not be bundled.
   If `es_data` and `grafana_storage` are absent, `zip` still succeeds.

6. **Restore alarm notifier** for developers who need the file in-tree:

```bash
cd OSSMediatorCollector
if [ -f resources/alarm_notifier.yaml_bkp ] && [ ! -f resources/alarm_notifier.yaml ]; then
  mv resources/alarm_notifier.yaml_bkp resources/alarm_notifier.yaml
fi
cd ..
```

## What This Updates / Does
- `OSSMediatorCollector/bin/`, `ElasticsearchPlugin/bin/` — populated by `make docker_build`.
- `OSSMediatorCollector/package/OSSMediatorCollector-<VERSION>.zip`
- `ElasticsearchPlugin/package/ElasticsearchPlugin-<VERSION>.zip`
- `MediatorSetup/OSSMediatorCollector-<VERSION>.zip`, `MediatorSetup/ElasticsearchPlugin-<VERSION>.zip` (copied)
- `MediatorSetup/OSS_Package-<VERSION>.zip` — final deliverable
- Temporarily renames `alarm_notifier.yaml` during collector packaging, then restores it

Does not modify `CHANGELOG.md` unless the user requests a release note separately.

## Verification
1. Files exist and are non-empty:
   - `OSSMediatorCollector/package/OSSMediatorCollector-${VERSION}.zip`
   - `ElasticsearchPlugin/package/ElasticsearchPlugin-${VERSION}.zip`
   - `MediatorSetup/OSS_Package-${VERSION}.zip`
2. `OSSMediatorCollector/resources/alarm_notifier.yaml` is present after restore (step 6).
3. Optional: list archives — `unzip -l MediatorSetup/OSS_Package-${VERSION}.zip | head`

## Failure Handling
- `docker build` fails: fix Docker/build errors before `build_package`; do not ship a package without step 1.
- `make build_package` fails with missing `bin/*`: re-run `make docker_build` from the repo root.
- `alarm_notifier.yaml` already missing: restore from `alarm_notifier.yaml_bkp` or abort; do not leave the repo without one of the two files long term.
- `zip` missing on Windows: install `zip` in Git Bash or use WSL; do not substitute PowerShell `Compress-Archive` without user approval (paths differ).

## Rollback
```bash
cd OSSMediatorCollector && \
  { [ -f resources/alarm_notifier.yaml_bkp ] && mv -f resources/alarm_notifier.yaml_bkp resources/alarm_notifier.yaml; true; } && \
  cd ..
rm -f MediatorSetup/OSSMediatorCollector-*.zip MediatorSetup/ElasticsearchPlugin-*.zip MediatorSetup/OSS_Package-*.zip
```

Re-run `make clean` in `OSSMediatorCollector` and `ElasticsearchPlugin` only if the user wants to discard `bin/` and `package/` artifacts.

## Outputs / Artifacts
- `MediatorSetup/OSS_Package-<VERSION>.zip` — report full path and size to the user.
- Short summary: VERSION used, whether alarm notifier was excluded from collector zip and restored in the tree.