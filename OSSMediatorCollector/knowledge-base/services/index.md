# Services

* [collector (OSSMediatorCollector binary)](collector.md) - The long-running collector process — parses flags, sets up logging, authenticates every user, starts data collection and logs out on SIGINT/SIGTERM.
* [storesecret CLI](storesecret.md) - Interactive helper binary that prompts for each configured user's password or AD token pair and stores them base64-encoded under .secret/ for the collector to read.
