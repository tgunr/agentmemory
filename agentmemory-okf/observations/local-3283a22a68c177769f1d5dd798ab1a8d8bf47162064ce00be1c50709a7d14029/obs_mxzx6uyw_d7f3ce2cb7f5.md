---
type: CommandRun
title: Hermes scripts and OKF index status inspection
description: Terminal command verifying scripts, data directory, running processes, and port 3111
resource: agentmemory://observation/obs_mxzx6uyw_d7f3ce2cb7f5
tags: ["nightly index maintenance", "environment variable passthrough", "process monitoring", "インデックス処理", "commandrun"]
timestamp: 2026-12-23T09:18:10.760755+00:00
source: agentmemory
session_id: local-3283a22a68c177769f1d5dd798ab1a8d8bf47162064ce00be1c50709a7d14029
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command was executed to inspect Hermes indexing infrastructure: it listed index-related Python and shell scripts, checked the OKF data directory contents, verified running node/bash processes, and probed port 3111. The output confirms active index.mjs execution and a nightly indexing setup with indexed.json and logs present.

## Facts
- Three scripts exist under /home/davec/.hermes/scripts/: consolidate_conversations.py (4809 bytes), nightly_okf_index.sh (1674 bytes, executable), okf_to_agentmemory.py (9802 bytes)
- /home/davec/data/okf/ contains bundle/, hermes/, incoming/, indexed.json (156872 bytes), kilo/, nightly.log (9365 bytes)
- Process 8486 runs /usr/bin/node .output/server/index.mjs
- Process 609621 is a bash wrapper passing numerous API keys and tokens via environment variable passthrough (values masked)
- Command completed successfully in 1933ms with no error

## Concepts
- nightly index maintenance
- environment variable passthrough
- process monitoring
- インデックス処理

## Files
- `/home/davec/.hermes/scripts/consolidate_conversations.py`
- `/home/davec/.hermes/scripts/nightly_okf_index.sh`
- `/home/davec/.hermes/scripts/okf_to_agentmemory.py`
- `/home/davec/data/okf/indexed.json`
- `/home/davec/data/okf/nightly.log`

_Importance: 5 · Confidence: 1_
