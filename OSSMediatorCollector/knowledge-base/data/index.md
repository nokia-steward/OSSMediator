# Data

* [Response files (collector output contract)](response-files.md) - Directory layout, file-naming scheme and JSON content of the response files the collector writes under each user's response_dest — the contract ElasticsearchPlugin reads.
* [Checkpoint files](checkpoint-files.md) - Per-user, per-API, per-network files under ./checkpoints holding the last received PM/FM event time, used as the start_timestamp of the next request so collection resumes without gaps after a restart.
* [Secret files (.secret/.<email>)](secret-files.md) - Per-user credential files written by storesecret and read at collector startup; one base64 password for PASSWORD users, or a base64 access/refresh token pair for ADTOKEN users that the collector rewrites after every refresh.
