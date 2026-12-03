---
type: Data Model
title: Secret files (.secret/.<email>)
description: Per-user credential files written by storesecret and read at collector startup; one base64 password for PASSWORD users, or a base64 access/refresh token pair for ADTOKEN users that the collector rewrites after every refresh.
resource: https://github.com/nokia/OSSMediator/blob/develop/OSSMediatorCollector/storesecret/storesecret.go
tags: [data, secrets, credentials, security]
timestamp: 2026-04-23T18:02:56+05:30
source_files:
  - OSSMediatorCollector/storesecret/storesecret.go
  - OSSMediatorCollector/pkg/utils/utils.go
  - OSSMediatorCollector/pkg/ndacapis/um_apis.go
generated_by: catalogify/0.9.2
open_questions:
  - "Should the secret files be encrypted at rest? base64 provides no confidentiality."
  - "When the collector rewrites an ADTOKEN secret after refresh, the write is not atomic (os.WriteFile). Could a crash mid-write leave a truncated file that prevents the next start?"
---

# Purpose

Credentials are kept out of `conf.json` and live in one file per user. The
collector looks the file up by the user's `email_id`. The location is
relative to the working directory, so `storesecret` and `collector` must be
run from the same directory (normally the installed `bin/`).

# Schema

Path: `.secret/.<email_id>` (mode `0600`; directory created with `0600` by
storesecret).

| `auth_type` | Content |
| --- | --- |
| `PASSWORD` or empty | `base64(password)` — single line. |
| `ADTOKEN` | `base64(access_token)` + `\n` + `base64(refresh_token)`. |

The values themselves are never logged by the collector. Do not copy real
files into tickets or this knowledge base.

# Lifecycle

| Step | Actor |
| --- | --- |
| Create / update | [storesecret](../services/storesecret.md), run interactively (README recommends `sudo`). |
| Read at startup | `ReadPassword` / `ReadSessionToken` in [utils](../modules/utils.md), from the [collector](../services/collector.md). |
| Rewrite after each successful ADTOKEN refresh | `callRefreshAPI` in [session management](../modules/session-management.md). |

# Gotchas

- **ADTOKEN files are live state, not just input.** Since 4.4 the collector
  persists every refreshed token pair back to the file, so a restart uses
  the latest refresh token. Restoring an old copy of `.secret/` can hand the
  collector an already-rotated refresh token. The format was defined with
  ABAC support (`3713495`).
- **Format depends on `auth_type`.** Switching a user between PASSWORD and
  ADTOKEN requires re-running storesecret. The empty-`auth_type` → PASSWORD
  default is applied consistently by both binaries (`dfdbb87`).

# Citations

1. `3713495` — merging token based auth code.
2. `dfdbb87` — Making auth_type optional and unit test update.
3. `3727710` — updated storesecet.
