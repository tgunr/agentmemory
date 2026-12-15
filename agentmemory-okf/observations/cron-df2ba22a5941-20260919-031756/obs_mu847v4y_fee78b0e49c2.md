---
type: FileRead
title: Read nightly OKF indexing script
description: Inspecting /Users/davec/.hermes/scripts/nightly_okf_index.sh
resource: agentmemory://observation/obs_mu847v4y_fee78b0e49c2
tags: ["ETL pipeline", "AgentMemory", "OKF bundle", "idempotency", "data consolidation", "fileread"]
timestamp: 2026-09-19T08:18:15.007115+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20260919_031756
importance: 5
confidence: 1
---
# Summary

The user read the nightly orchestration script to understand the data pipeline from raw conversations (Kilo/Hermes/ChatGPT/Abacus) to AgentMemory and finally to basic-memory notes. This script acts as the core ETL process for the system's long-term memory.

## Facts
- The script rebuilds a unified OKF bundle (Kilo + Hermes) and indexes it into AgentMemory.
- It executes four main Python processes: consolidate_conversations.py, chatgpt_to_okf.py, abacus_to_okf.py, and okf_to_agentmemory.py.
- The final step (am_to_basic_memory.py) distills AgentMemory session summaries into human-readable notes.
- All operations are designed to be idempotent using content hashes or session IDs.
- Logs are written to $HOME/data/consolidated-okf/nightly.log.

## Concepts
- ETL pipeline
- AgentMemory
- OKF bundle
- idempotency
- data consolidation

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 5 · Confidence: 1_
