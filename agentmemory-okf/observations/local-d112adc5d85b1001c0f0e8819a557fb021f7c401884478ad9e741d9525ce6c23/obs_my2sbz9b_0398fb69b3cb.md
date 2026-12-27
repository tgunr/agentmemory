---
type: FileRead
title: Read nightly OKF indexing script
description: /home/davec/.hermes/scripts/nightly_okf_index.sh
resource: agentmemory://observation/obs_my2sbz9b_0398fb69b3cb
tags: ["nightly OKF bundle rebuild", "AgentMemory indexing", "detached background process (setsid nohup)", "idempotent pipeline", "fileread"]
timestamp: 2026-12-25T09:25:30.047280+00:00
source: agentmemory
session_id: local-d112adc5d85b1001c0f0e8819a557fb021f7c401884478ad9e741d9525ce6c23
importance: 3
confidence: 1
---
# Summary

Read the nightly OKF index script that orchestrates bundle rebuilding, external-platform adapters, detached AgentMemory indexing, and basic-memory distillation. The script is idempotent, detaches the slow indexer to avoid SIGTERM on caller timeout, and logs everything to nightly.log.

## Facts
- Script rebuilds unified OKF bundle (Kilo + Hermes) nightly via consolidate_conversations.py
- Runs idempotent external adapters: chatgpt_to_okf.py and abacus_to_okf.py
- Indexes into AgentMemory via okf_to_agentmemory.py --bundle $HOME/data/okf/bundle, detached with setsid nohup to survive caller timeouts (~5s/doc)
- Skips indexing if HERMES_OKF_NO_INDEX=1 or if indexer is already running (pgrep check)
- Distills AM session summaries into basic-memory notes via am_to_basic_memory.py
- All output logged to $HOME/data/okf/nightly.log; operations are idempotent

## Concepts
- nightly OKF bundle rebuild
- AgentMemory indexing
- detached background process (setsid nohup)
- idempotent pipeline

## Files
- `/home/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 3 · Confidence: 1_
