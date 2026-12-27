---
type: FileRead
title: Read nightly OKF index cron script
description: /Users/davec/.hermes/scripts/nightly_okf_index.sh
resource: agentmemory://observation/obs_mxzx5u3j_e0008a46a61a
tags: ["cron job", "nightly index", "AgentMemory", "OKF bundle", "idempotent pipeline", "データパイプライン", "fileread"]
timestamp: 2026-12-23T09:17:22.975969+00:00
source: agentmemory
session_id: local-64c29e9df07d88e68f48ce69b5eeb471c38f06fc019ee77471f77f56a8384792
importance: 5
confidence: 1
---
# Summary

Read the nightly cron script that rebuilds the unified OKF bundle (Kilo + Hermes), syncs external platform adapters, indexes into AgentMemory, and distills session summaries to basic-memory. The pipeline is idempotent and logs all output to a nightly log file.

## Facts
- Tool: read_file, path: /Users/davec/.hermes/scripts/nightly_okf_index.sh, 24 lines, 1094 bytes
- Script is idempotent; logs to $HOME/data/consolidated-okf/nightly.log
- Step 1: Rebuild bundle via consolidate_conversations.py (reads live Kilo tasks + Hermes state.db)
- Step 1b: Run external adapters chatgpt_to_okf.py and abacus_to_okf.py with raw archive fallback
- Step 2: Index bundle into AgentMemory via okf_to_agentmemory.py (skips unchanged via content hash)
- Step 3: Distill AM session summaries into basic-memory notes via am_to_basic_memory.py
- Triggered by cron task_id: cron:df2ba22a5941:6b0b85d27a76451f87c46283567567fd, duration 557ms, status ok

## Concepts
- cron job
- nightly index
- AgentMemory
- OKF bundle
- idempotent pipeline
- データパイプライン

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 5 · Confidence: 1_
