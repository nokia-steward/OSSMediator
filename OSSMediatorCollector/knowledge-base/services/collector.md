---
type: Service
title: collector (OSSMediatorCollector binary)
description: The long-running collector process — parses flags, sets up logging, authenticates every user, starts data collection and logs out on SIGINT/SIGTERM.
resource: https://github.com/nokia/OSSMediator/blob/develop/OSSMediatorCollector/cmd/collector.go
tags: [service, entrypoint, cli, logging, lifecycle]
timestamp: 2026-02-13T15:46:25+05:30
source_files:
  - OSSMediatorCollector/cmd/collector.go
generated_by: catalogify/0.9.2
open_questions:
  - "Is it intentional that a single user's login failure at startup (log.Fatalf) stops collection for all other configured users, or should failed users be skipped?"
  - "Is `-log_level` meant to accept 6 (TRACE) as logrus does, or is 5 (DEBUG) the supported maximum as the usage text says?"
  - "Should the process exit non-zero on SIGTERM when one or more logouts fail? It currently always exits 0."
---

# Responsibilities

`cmd/collector.go` is the process entry point for the `collector` binary. It
runs a strictly ordered startup sequence (flags → logger → config →
validation → HTTP client → per-user authentication → checkpoint and response
directories → token-refresh goroutines → data collection), then blocks
forever in a signal handler. All real work happens in goroutines started by
[ndacapis](../modules/ndacapis.md); `main` itself only bootstraps and tears
down.

# Interfaces

The public surface is the command line, not Go symbols.

| Symbol / flag | Purpose |
| --- | --- |
| `main()` | Ordered bootstrap; any startup error is fatal. |
| `parseFlags()` | Registers the CLI flags below. |
| `initLogger(logDir, logLevel)` | logrus to `collector.log` with lumberjack rotation (100 MB × 10 backups, 20 days, gzip); falls back to stdout. |
| `shutdownHook()` | Waits for SIGINT/SIGTERM, calls `ndacapis.Logout` for every user, exits 0. |
| `-conf_file` | Config path, default `../resources/conf.json`. |
| `-cert_file` | CA certificate for the API gateway; empty means system roots. |
| `-skip_tls` | Disables TLS verification for API gateway calls. |
| `-log_dir` / `-log_level` | Default `../log` and 4 (INFO). |
| `-enable_console_log` | Log to stdout instead of file. |
| `-v` | Prints `appVersion` (injected via `-ldflags -X main.appVersion`). |

# Startup sequence

1. `config.ReadConfig` then `validator.ValidateConf` — both fatal on error.
2. `ndacapis.CreateHTTPClient(certFile, skipTLS)` — must run **after**
   config is loaded because it reads `proxy` and `timeout` from
   `config.Conf` (`c2598f1`).
3. For each user: `PASSWORD` → `utils.ReadPassword` + `ndacapis.Login`;
   otherwise → `utils.ReadSessionToken` + `ndacapis.TokenAuthorize`. Any
   failure is fatal for the whole process.
4. Create `./checkpoints`.
5. For each user: start `go ndacapis.RefreshToken(user)` and create one
   response sub-directory per configured API (NHG, optional GNG, org/account
   APIs for ADTOKEN users, every metric and SIM API).
6. `ndacapis.StartDataCollection()` — blocks until the first aligned tick
   (see [ndacapis](../modules/ndacapis.md)), then returns with tickers running.
7. `shutdownHook()`.

# Dependencies

- Reads configuration through [config](../modules/config.md) and validates it
  with [validator](../modules/validator.md).
- Calls [ndacapis](../modules/ndacapis.md) for the HTTP client, scheduler,
  and — via [session management](../modules/session-management.md) — login,
  token authorisation, refresh and logout.
- Calls [utils](../modules/utils.md) to read secrets and create response
  directories.
- Credentials must have been stored beforehand by
  [storesecret](storesecret.md) in the [secret files](../data/secret-files.md)
  format.
- External: `github.com/sirupsen/logrus`, `gopkg.in/natefinch/lumberjack.v2`.

Co-change: `OSSMediatorCollector/cmd` moves with `OSSMediatorCollector/pkg`
in 90% of its commits (lift 6.1) — new config fields almost always need a
matching directory-creation or flag change here.

# Gotchas

- **Config must be loaded before the HTTP client is built.** Proxy and
  timeout settings are read from `config.Conf` inside `CreateHTTPClient`;
  calling it earlier would silently build a client with zero timeout and no
  proxy (`c2598f1`).
- **Response directories are created only at startup.** Adding an API to
  `conf.json` requires a restart; `CreateResponseDirectory` failures are
  fatal. The NHG/GNG directory creation was rewritten when the two list APIs
  were merged under `list_network_api` (`500a405`).
- **ADTOKEN users skip login entirely.** They are authorised from the stored
  token pair, and logout for them only flips `IsSessionAlive` — there is no
  server-side logout call (`3713495`).

# Notes

- The usage text prints `-enable_console_long`; the real flag is
  `-enable_console_log`.
- The standard library `log` package is redirected to `io.Discard` when file
  logging is active, so any third-party code using `log.Printf` is silenced.

# Citations

1. `c2598f1` — 4.6.2 changes (proxy and timeout read in `CreateHTTPClient`).
2. `500a405` — Bug fix for concurrent nhg and gngn API call.
3. `3713495` — merging token based auth code.
4. `dac3b28` — Adding version flag.
