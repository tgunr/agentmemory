---
type: FileRead
title: Read nightly OKF bundle indexing script
description: /Users/davec/.hermes/scripts/nightly_okf_index.sh
resource: agentmemory://observation/obs_mtg10m7z_8137b39dedb8
tags: ["OKF bundle indexing", "AgentMemory", "idempotent sync", "Kilo + Hermes state consolidation", "fileread"]
timestamp: 2026-08-30T16:31:05.083480+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 5
confidence: 1
---
# Summary

Read the nightly_okf_index.sh bash script that orchestrates rebuilding the OKF bundle and indexing conversations into AgentMemory. It runs two Python scripts sequentially, logging output and exit codes, and is designed to be idempotent by skipping unchanged content.

## Facts
- Script is at /Users/davec/.hermes/scripts/nightly_okf_index.sh, 16 lines, 649 bytes
- It rebuilds the unified OKF bundle (Kilo + Hermes) and indexes into AgentMemory nightly
- Step 1 runs consolidate_conversations.py which reads live Kilo tasks and Hermes state.db
- Step 2 runs okf_to_agentmemory.py with --bundle pointing to $HOME/data/consolidated-okf/bundle
- Script is idempotent: only new/changed conversations are pushed via content hash skipping
- Logs are written to $HOME/data/consolidated-okf/nightly.log with timestamp and exit code

## Concepts
- OKF bundle indexing
- AgentMemory
- idempotent sync
- Kilo + Hermes state consolidation

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 5 · Confidence: 1_
