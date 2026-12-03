# Modules

* [config package](config.md) - Loads conf.json into the global config.Conf, applies defaults, and defines the per-user runtime state (tokens, network lists, locks) shared by every collector goroutine.
* [validator package](validator.md) - Fail-fast validation of the loaded collector configuration — required APIs, PM/FM type combinations, delay/limit ranges and proxy settings.
* [ndacapis package — scheduler and HTTP client](ndacapis.md) - The core of the collector — builds the shared HTTP client (TLS, proxy, timeout), runs the per-user/per-API ticker scheduler aligned to 15-minute boundaries, and provides the common request/response helpers.
* [Session management (login, token refresh, logout)](session-management.md) - Owns each user's NDAC session — password login or AD-token authorisation, a per-user refresh loop that renews tokens 30s before JWT expiry with exponential-backoff retries, and logout on shutdown.
* [Network discovery (NHG, GNG, organisations and accounts)](network-discovery.md) - Periodically resolves which networks each user may collect from — active NHGs and fully-activated GNGs, filtered by slice_ids — and, for ABAC users, the organisation/account context attached to each network.
* [Metric collection (PM / FM data)](metric-collection.md) - Polls the NDAC pmdata and fmdata APIs for every discovered network with bounded concurrency, pagination via search_after_key, retry on 500s, checkpointing, alarm notification and JSON file output.
* [SIM collection](sim-collection.md) - Polls the NDAC SIM inventory APIs — per-NHG SIMs, account SIMs and access-point SIMs — with page-number pagination and writes each page to disk.
* [Alarm notifier](alarm-notifier.md) - Optional webhook alerting on FM data — filters alarms by severity threshold or per-domain rules, de-duplicates within alarm_sync_duration, and posts MS Teams markdown or JSON payloads.
* [utils package](utils.md) - File-system helpers shared by the collector — response file writing, per-API checkpoint read/write, the PM/FM time-window calculation, and decoding of stored secrets.
