---
type: FileRead
title: Read nightly OKF indexing script
description: /Users/davec/.hermes/scripts/nightly_okf_index.sh
resource: agentmemory://observation/obs_mt6ywdcy_489ca524c233
tags: ["data pipeline", "idempotent indexing", "AgentMemory", "OKF bundle", "fileread"]
timestamp: 2026-08-24T08:21:52.159515+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20260824_031708
importance: 4
confidence: 1
---
# Summary

The user examined the shell script responsible for the nightly data pipeline. This pipeline consolidates conversations and synchronizes them with AgentMemory.

## Facts
- The script rebuilds the unified OKF bundle (Kilo + Hermes) nightly.
- It runs consolidate_conversations.py to rebuild the bundle.
- It runs okf_to_agentmemory.py to index the bundle into AgentMemory using content hashing for idempotency.
- Logs are stored in $HOME/data/consolidated-okf/nightly.log.

## Concepts
- data pipeline
- idempotent indexing
- AgentMemory
- OKF bundle

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 4 · Confidence: 1_
