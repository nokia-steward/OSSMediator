---
okf_version: "0.1"
---

# Architecture

* [OSSMediatorCollector architecture overview](architecture/overview.md) - Start here — what the OSSMediatorCollector does, how its packages fit together, and where it sits in the wider OSSMediator pipeline.

# Services

* [collector (OSSMediatorCollector binary)](services/collector.md) - The long-running collector process — parses flags, sets up logging, authenticates every user, starts data collection and logs out on SIGINT/SIGTERM.
* [storesecret CLI](services/storesecret.md) - Interactive helper binary that prompts for each configured user's password or AD token pair and stores them base64-encoded under .secret/ for the collector to read.

# Modules

* [config package](modules/config.md) - Loads conf.json into the global config.Conf, applies defaults, and defines the per-user runtime state (tokens, network lists, locks) shared by every collector goroutine.
* [validator package](modules/validator.md) - Fail-fast validation of the loaded collector configuration — required APIs, PM/FM type combinations, delay/limit ranges and proxy settings.
* [ndacapis package — scheduler and HTTP client](modules/ndacapis.md) - The core of the collector — builds the shared HTTP client (TLS, proxy, timeout), runs the per-user/per-API ticker scheduler aligned to 15-minute boundaries, and provides the common request/response helpers.
* [Session management (login, token refresh, logout)](modules/session-management.md) - Owns each user's NDAC session — password login or AD-token authorisation, a per-user refresh loop that renews tokens 30s before JWT expiry with exponential-backoff retries, and logout on shutdown.
* [Network discovery (NHG, GNG, organisations and accounts)](modules/network-discovery.md) - Periodically resolves which networks each user may collect from — active NHGs and fully-activated GNGs, filtered by slice_ids — and, for ABAC users, the organisation/account context attached to each network.
* [Metric collection (PM / FM data)](modules/metric-collection.md) - Polls the NDAC pmdata and fmdata APIs for every discovered network with bounded concurrency, pagination via search_after_key, retry on 500s, checkpointing, alarm notification and JSON file output.
* [SIM collection](modules/sim-collection.md) - Polls the NDAC SIM inventory APIs — per-NHG SIMs, account SIMs and access-point SIMs — with page-number pagination and writes each page to disk.
* [Alarm notifier](modules/alarm-notifier.md) - Optional webhook alerting on FM data — filters alarms by severity threshold or per-domain rules, de-duplicates within alarm_sync_duration, and posts MS Teams markdown or JSON payloads.
* [utils package](modules/utils.md) - File-system helpers shared by the collector — response file writing, per-API checkpoint read/write, the PM/FM time-window calculation, and decoding of stored secrets.

# APIs

* [NDAC API gateway endpoints consumed by the collector](apis/ndac-apigw.md) - The upstream NDAC REST endpoints the collector calls — session, organisation/account, network listing, PM/FM and SIM APIs — with methods, parameters and response envelopes.

# Data

* [Response files (collector output contract)](data/response-files.md) - Directory layout, file-naming scheme and JSON content of the response files the collector writes under each user's response_dest — the contract ElasticsearchPlugin reads.
* [Checkpoint files](data/checkpoint-files.md) - Per-user, per-API, per-network files under ./checkpoints holding the last received PM/FM event time, used as the start_timestamp of the next request so collection resumes without gaps after a restart.
* [Secret files (.secret/.<email>)](data/secret-files.md) - Per-user credential files written by storesecret and read at collector startup; one base64 password for PASSWORD users, or a base64 access/refresh token pair for ADTOKEN users that the collector rewrites after every refresh.

# Operations

* [Collector configuration (resources/conf.json)](operations/collector-config.md) - Shape, defaults and validation rules of conf.json — users, API paths and intervals, paging limits, delay, concurrency, proxy and timeout — with sizing guidance.
* [Alarm notifier configuration (resources/alarm_notifier.yaml)](operations/alarm-notifier-config.md) - Optional YAML that enables webhook alarm notifications — webhook URL, severity threshold or per-domain filters, re-notify interval, grouping, clear-event handling and message format.
* [Build, test and packaging](operations/build-and-packaging.md) - How the collector and storesecret binaries are built, tested, versioned and packaged — Makefile targets, the two-stage Docker build, Sonar settings and Go module layout.
