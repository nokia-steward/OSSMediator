---
type: Module
title: Session management (login, token refresh, logout)
description: Owns each user's NDAC session — password login or AD-token authorisation, a per-user refresh loop that renews tokens 30s before JWT expiry with exponential-backoff retries, and logout on shutdown.
resource: https://github.com/nokia/OSSMediator/blob/develop/OSSMediatorCollector/pkg/ndacapis/um_apis.go
tags: [module, authentication, session, jwt, retry, abac, rbac]
timestamp: 2026-04-23T18:02:56+05:30
source_files:
  - OSSMediatorCollector/pkg/ndacapis/um_apis.go
generated_by: catalogify/0.9.2
open_questions:
  - "While retryLogin / retryADRefresh are looping (up to 16 minutes between attempts), RefreshDone stays open, so every API call for that user blocks rather than skipping. Is blocking the intended behaviour?"
  - "user.RefreshDone is reassigned from the refresh goroutine while API goroutines read it without synchronisation; is a data race here acceptable, or should the channel swap be guarded?"
  - "jwt.Parse is called with a nil key func purely to read `exp`; an access token without an `exp` claim would panic on the type assertion. Does NDAC guarantee `exp` on every token, including Azure-issued ones?"
  - "For ADTOKEN users the backoff resets to 90s after exceeding 16 minutes and retries forever; is there an expected alerting path when an AD refresh token has been revoked?"
---

# Responsibilities

`um_apis.go` manages the full token lifecycle for every configured user.
At startup the [collector](../services/collector.md) calls `Login`
(PASSWORD users) or `TokenAuthorize` (ADTOKEN users). It then starts one
long-lived `RefreshToken` goroutine per user, which sleeps until 30 seconds
before the JWT `exp`, calls the refresh API, and on failure falls back to
re-login (RBAC) or retried refresh (ABAC) with exponential backoff. `Logout`
runs from the shutdown hook.

# Interfaces

| Symbol | Purpose |
| --- | --- |
| `Login(user)` | POST `um_api.login` with email/password; stores tokens via `setToken`. |
| `TokenAuthorize(user, sessionToken)` | Builds a session from a stored `access\nrefresh` pair (no network call). |
| `RefreshToken(user)` | Per-user refresh loop goroutine; never returns. |
| `Logout(user)` | POST `um_api.logout` for PASSWORD users; ADTOKEN users only flip `IsSessionAlive`. |
| `setToken(response, user)` | Parses JWT `exp` into `SessionToken.ExpiryTime`; sets `IsSessionAlive = true`. |
| `getRefreshDuration(user)` | `ExpiryTime - now - 30s`. |
| `callRefreshAPI(apiURL, user)` | POST refresh; decodes `UMResponse` or `AzureRefreshResponse`; ADTOKEN tokens are persisted back to `.secret/`. |
| `retryLogin(backoff, user, done)` | Re-login loop with backoff. |
| `retryADRefresh(apiURL, backoff, user, done)` | Azure refresh retry loop with backoff. |
| `UMResponse` / `AzureRefreshResponse` | Response shapes for UM and Azure refresh APIs. |
| `LoginRequestBody` / `RefreshAndLogoutRequestBody` | Request bodies. |

# Refresh state machine

```text
start:   recreate RefreshDone
         if token already expired OR user is ADTOKEN -> refresh now
         close(RefreshDone)
loop:    sleep until exp - 30s
         RefreshDone = new channel            # API calls now block
         refresh
           ok           -> alive
           fail, RBAC   -> Login; fail -> retryLogin (blocks until success)
           fail, ABAC   -> retryADRefresh (blocks until success)
         if next duration < 10s:
           RBAC -> Login (retryLogin on failure)
           ABAC -> mark not alive, retry in 5s
         close(RefreshDone)                   # API calls resume
```

Backoff: start 90s, ×2 each failure, reset to 90s once ≥ 16 min.

# Dependencies

- Reads/writes `User.SessionToken`, `RefreshDone`, `IsSessionAlive` from
  [config](config.md); endpoints come from `um_api` and
  `azure_session_api` in [collector configuration](../operations/collector-config.md).
- Uses `doRequest` / `checkStatusCode` from [ndacapis](ndacapis.md) and
  `CurrentTime` from [utils](utils.md).
- Writes refreshed ADTOKEN pairs in the [secret files](../data/secret-files.md)
  format, the same format [storesecret](../services/storesecret.md) creates.
- Every data path — [network discovery](network-discovery.md),
  [metric collection](metric-collection.md),
  [SIM collection](sim-collection.md) — waits on `RefreshDone`.
- External: `github.com/golang-jwt/jwt/v5`, `github.com/sirupsen/logrus`.

# Gotchas

- **API calls must wait for an in-flight refresh.** The gate moved from a
  `sync.WaitGroup` to the `RefreshDone` channel in 4.6.3 (`ccb4828`); a new
  call site that reads `SessionToken` without first waiting on `RefreshDone`
  can send an expired token mid-refresh.
- **ADTOKEN users always refresh at startup.** The stored token pair may be
  arbitrarily old, so 4.6.2 refreshes immediately when the token is expired
  or the user is ADTOKEN, and serialises refresh cycles with a mutex
  (`c2598f1`, which also fixed the crash on Azure refresh failure).
- **An Azure refresh failure must never exit the process.** Earlier code
  called `os.Exit(0)` on 4xx refresh errors; 4.5.2 replaced that with
  `retryADRefresh`, which retries every error condition (`69f46dc`).
- **Backoff timings were tuned twice.** 5s→120s max was too aggressive and
  was raised to 60s→16min (`02095ad`), then the initial step to 90s
  (`d6bb315`). Treat these as protection for the NDAC UM service, not
  arbitrary numbers.
- **Refreshed AD tokens are written back to disk** (`.secret/.<email>`), so
  a restart picks up the latest refresh token rather than the original one
  stored by storesecret. If that write fails, it is only logged, and the next
  restart will use a stale refresh token.

# Citations

1. `ccb4828` — 4.6.3 changes (`RefreshDone` channel).
2. `c2598f1` — 4.6.2 changes (startup refresh, refresh mutex, Azure crash fix).
3. `69f46dc` — Dashboard update (introduces `retryADRefresh`; see CHANGELOG 4.5.2 "Added ADTOKEN refresh retry for all error conditions").
4. `02095ad` — increasing restart backoff duration.
5. `d6bb315` — code refactoring (initial backoff 60s → 90s).
6. `3713495` — merging token based auth code.
