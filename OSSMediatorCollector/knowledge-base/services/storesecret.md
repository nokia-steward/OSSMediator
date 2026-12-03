---
type: Service
title: storesecret CLI
description: Interactive helper binary that prompts for each configured user's password or AD token pair and stores them base64-encoded under .secret/ for the collector to read.
resource: https://github.com/nokia/OSSMediator/blob/develop/OSSMediatorCollector/storesecret/storesecret.go
tags: [service, cli, credentials, secrets]
timestamp: 2026-08-11T11:08:04+05:30
source_files:
  - OSSMediatorCollector/storesecret/storesecret.go
  - OSSMediatorCollector/storesecret/go.mod
generated_by: catalogify/0.9.2
open_questions:
  - "Is base64 encoding with 0600 file permissions the intended protection for stored credentials, or is encryption at rest planned? base64 is reversible by anyone who can read the file."
  - "os.MkdirAll(\".secret\", 0600) creates a directory without the execute bit; does this work on all target systems only because the README instructs running storesecret with sudo?"
  - "Why is storesecret a separate Go module (own go.mod) rather than a second cmd/ in the collector module?"
---

# Responsibilities

`storesecret` is a one-shot CLI shipped alongside `collector` in `bin/`. It
reads only the `users` array from `conf.json`, then for every user prompts
(without echo, via `golang.org/x/term`) for either a password or an
access/refresh token pair, and writes the result to `.secret/.<email_id>`
relative to the working directory. It must be re-run whenever a password or
token changes, followed by a collector restart.

# Interfaces

| Symbol / flag | Purpose |
| --- | --- |
| `main()` | Parses flags, reads config, creates `.secret/`, prompts. |
| `readConfig(confFile)` | Parses only `users[].email_id` and `users[].auth_type`. |
| `readPassword(conf)` | Dispatches on `auth_type`: `PASSWORD` or empty → password prompt; `ADTOKEN` → two token prompts. |
| `storePassword(user, password)` | Writes `base64(password)`. |
| `storeToken(user, accessToken, refreshToken)` | Writes `base64(access)\nbase64(refresh)`. |
| `-c` | Config path, default `../resources/conf.json`. |
| `-v` | Prints the injected `appVersion`. |

# Dependencies

- Produces the [secret files](../data/secret-files.md) consumed by
  [utils](../modules/utils.md) (`ReadPassword`, `ReadSessionToken`) and
  rewritten by [session management](../modules/session-management.md) after
  ADTOKEN refreshes.
- Shares the `users` schema of [collector configuration](../operations/collector-config.md)
  but parses it independently (no import of `collector/pkg/config`).
- Separate Go module `storesecret`; external: `golang.org/x/term`.
- Built by the `build_storesecret` target in
  [build and packaging](../operations/build-and-packaging.md).

Co-change: `OSSMediatorCollector/storesecret` moves with the rest of
`OSSMediatorCollector` in 83% of its commits (lift 3.4), mostly dependency
and Go-version bumps that are applied to both modules in lock-step.

# Gotchas

- **Empty `auth_type` means PASSWORD in both binaries.** storesecret's
  check `authType == "PASSWORD" || authType == ""` mirrors the default set
  in `config.ReadConfig`; changing one without the other makes the collector
  look for a file format storesecret never wrote (`dfdbb87`).
- **The token file format is a two-line contract.** ADTOKEN users get
  `base64(access)` + `\n` + `base64(refresh)`, which `utils.ReadSessionToken`
  splits on newline; a single-line file causes an index-out-of-range at
  collector startup (format introduced in `3713495`).
- **An unknown `auth_type` is silently skipped** — no prompt and no file —
  and the collector later fails at startup with "secret file not found".

# Citations

1. `3727710` — updated storesecet (module created).
2. `3713495` — merging token based auth code (ADTOKEN token pair).
3. `dfdbb87` — Making auth_type optional and unit test update.
