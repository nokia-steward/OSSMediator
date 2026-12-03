---
okf_version: "0.1"
---

# ElasticsearchPlugin Knowledge Catalog

* [Architecture](architecture/) - System purpose, structure, and how components fit together.
* [Services](services/) - Deployable units and runtime entry points.
* [Modules](modules/) - Go packages and their responsibilities.
* [Data](data/) - Document shapes indexed into OpenSearch/Elasticsearch.
* [Operations](operations/) - Configuration, build, and deployment artifacts.

# Architecture

* [Architecture Overview](architecture/overview.md) - Long-running CLI that watches collector output directories and bulk-indexes PM/FM and inventory data into OpenSearch.

# Services

* [ElasticsearchPlugin](services/elasticsearch-plugin.md) - Filesystem-to-OpenSearch bridge for OSSMediator PM/FM and inventory metrics.

# Modules

* [Configuration Package](modules/pkg-config.md) - Loads and validates `conf.json` settings including OpenSearch credentials and concurrency limits.
* [Elasticsearch Integration Package](modules/pkg-elasticsearch.md) - HTTP client, bulk indexing, retention cleanup, and cluster bootstrap for DAC KPI indices.
* [Utilities Package](modules/pkg-util.md) - fsnotify-based directory watching and local file retention cleanup.

# Data

* [PM and FM Metric Documents](data/pm-fm-metrics.md) - Bulk-indexed performance and fault-management JSON documents with index naming rules.
* [NHG Inventory Documents](data/nhg-inventory.md) - Network hardware group inventory flattened for the `nhg-data` index.
* [SIMs Inventory Documents](data/sims-inventory.md) - SIM, account-SIM, and access-point-SIM subscription documents.

# Operations

* [Plugin Configuration](operations/plugin-configuration.md) - `conf.json` schema for source directories, OpenSearch connection, and retention knobs.
* [Build and Deployment Pipeline](operations/build-and-deploy.md) - Docker multi-stage build, OpenSearch-backed unit tests, and zip packaging.
