# Operations

* [Collector configuration (resources/conf.json)](collector-config.md) - Shape, defaults and validation rules of conf.json — users, API paths and intervals, paging limits, delay, concurrency, proxy and timeout — with sizing guidance.
* [Alarm notifier configuration (resources/alarm_notifier.yaml)](alarm-notifier-config.md) - Optional YAML that enables webhook alarm notifications — webhook URL, severity threshold or per-domain filters, re-notify interval, grouping, clear-event handling and message format.
* [Build, test and packaging](build-and-packaging.md) - How the collector and storesecret binaries are built, tested, versioned and packaged — Makefile targets, the two-stage Docker build, Sonar settings and Go module layout.
