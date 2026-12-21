---
type: FileRead
title: Read nightly_okf_index.sh pipeline script
description: /Users/davec/.hermes/scripts/nightly_okf_index.sh
resource: agentmemory://observation/obs_mu0yzrct_2ec87ef37a63
tags: ["Nightly OKF bundle consolidation pipeline", "AgentMemory indexing with content-hash deduplication", "External-platform adapters (ChatGPT, Abacus)", "basic-memory notes distillation", "fileread"]
timestamp: 2026-09-14T08:17:35.545189+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20260914_031721
importance: 5
confidence: 1
---
# Summary

Read the nightly orchestration script that rebuilds the unified OKF bundle (Kilo + Hermes) and indexes it into AgentMemory, including external-platform adapters for ChatGPT and Abacus. The pipeline is idempotent and logs to nightly.log; one script name on line 22 is redacted.

## Facts
- Nightly bash script at /Users/davec/.hermes/scripts/nightly_okf_index.sh (24 lines, 1094 bytes)
- Step 1: runs consolidate_conversations.py to rebuild unified OKF bundle from Kilo tasks + Hermes state.db
- Step 1b: runs chatgpt_to_okf.py and abacus_to_okf.py adapters (idempotent, fallback to raw archives)
- Step 2: runs okf_to_agentmemory.py with --bundle flag to index into AgentMemory, skipping unchanged via content hash
- Step 3: runs a redacted script to distill AM session summaries into human-readable basic-memory notes
- All output appended to $HOME/data/consolidated-okf/nightly.log; exit code logged at end
- Script is idempotent — only new/changed conversations are pushed

## Concepts
- Nightly OKF bundle consolidation pipeline
- AgentMemory indexing with content-hash deduplication
- External-platform adapters (ChatGPT, Abacus)
- basic-memory notes distillation

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 5 · Confidence: 1_
