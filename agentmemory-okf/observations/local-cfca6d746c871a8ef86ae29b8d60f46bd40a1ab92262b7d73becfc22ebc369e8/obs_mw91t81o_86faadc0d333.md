---
type: FileRead
title: Read nightly OKF index script
description: /Users/davec/.hermes/scripts/nightly_okf_index.sh
resource: agentmemory://observation/obs_mw91t81o_86faadc0d333
tags: ["OKF bundle", "AgentMemory indexing", "idempotent pipeline", "data consolidation", "fileread"]
timestamp: 2026-11-09T09:18:03.512056+00:00
source: agentmemory
session_id: local-cfca6d746c871a8ef86ae29b8d60f46bd40a1ab92262b7d73becfc22ebc369e8
importance: 4
confidence: 1
---
# Summary

The user inspected the nightly orchestration script which manages the end-to-end pipeline from conversation consolidation and platform adaptation (ChatGPT/Abacus) to AgentMemory indexing and basic-memory note distillation.

## Facts
- The script rebuilds a unified OKF bundle (Kilo + Hermes) and indexes it into AgentMemory.
- It uses python3 scripts: consolidate_conversations.py, chatgpt_to_okf.py, abacus_to_okf.py, okf_to_agentmemory.py, and am_to_basic_memory.py.
- The process is idempotent, using content hashes and session IDs to avoid redundant work.
- Logs are written to $HOME/data/consolidated-okf/nightly.log.

## Concepts
- OKF bundle
- AgentMemory indexing
- idempotent pipeline
- data consolidation

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 4 · Confidence: 1_
