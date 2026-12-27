---
type: CommandRun
title: Nightly OKF indexer status check passed
description: Validated script syntax, confirmed indexer process running, counted 213 indexed docs
resource: agentmemory://observation/obs_mxu8sdv4_7c5ee36d6c9d
tags: ["nightly indexer", "agent memory", "content hash deduplication", "detached process", "bash syntax check", "okf_to_agentmemory.py", "commandrun"]
timestamp: 2026-12-19T09:56:13.744333+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 5
confidence: 1
---
# Summary

A post-tool-call observation verified the nightly OKF indexer pipeline. The shell script passed syntax validation, the indexer is confirmed alive as a detached process (PID 2709955, ~2 minutes runtime) processing the bundle at /home/davec/data/okf/bundle, and the agent memory index holds 213 documents. The script's guard logic prevents duplicate concurrent indexer runs.

## Facts
- bash -n syntax check on /home/davec/.hermes/scripts/nightly_okf_index.sh returned SYNTAX_OK
- Lines 18-30 of nightly_okf_index.sh show pgrep guard and detached launch via setsid nohup for okf_to_agentmemory.py
- Indexer process PID 2709955 running for 01:56: python3 /home/davec/.hermes/scripts/okf_to_agentmemory.py --bundle /home/davec/data/okf/bundle
- /home/davec/data/okf/indexed.json contains 213 indexed documents
- Indexing is skipped if HERMES_OKF_NO_INDEX=1 or if an indexer instance is already running

## Concepts
- nightly indexer
- agent memory
- content hash deduplication
- detached process
- bash syntax check
- okf_to_agentmemory.py

## Files
- `/home/davec/.hermes/scripts/nightly_okf_index.sh`
- `/home/davec/.hermes/scripts/okf_to_agentmemory.py`
- `/home/davec/data/okf/indexed.json`
- `/home/davec/data/okf/bundle`

_Importance: 5 · Confidence: 1_
