---
type: FileRead
title: Read nightly OKF indexing script
description: Inspection of /Users/davec/.hermes/scripts/nightly_okf_index.sh
resource: agentmemory://observation/obs_mx1mm2x2_203a4fdf5e6c
tags: ["OKF (Open Knowledge Format)", "AgentMemory indexing", "Data pipeline orchestration", "Idempotent data processing", "Kilo + Hermes integration", "fileread"]
timestamp: 2026-11-29T09:17:55.142500+00:00
source: agentmemory
session_id: local-2be8cfa5fb3975984360599ea8bd562c4e9e0f7354021126703b7b49296fbffa
importance: 5
confidence: 1
---
# Summary

The user read the nightly orchestration script to understand the data pipeline for OKF (Open Knowledge Format) bundles. This script manages the flow from raw conversation data through platform adapters to AgentMemory indexing and final memory distillation.

## Facts
- The script rebuilds a unified OKF bundle (Kilo + Hermes).
- It uses consolidate_conversations.py to rebuild the bundle from live tasks and state.db.
- It runs platform adapters for ChatGPT and Abacus via chatgpt_to_okf.py and abacus_to_okf.py.
- The bundle is indexed into AgentMemory using okf_to_agentmemory.py.
- Session summaries are distilled into basic-memory notes via am_to_basic_memory.py.
- The process is idempotent and logs to $HOME/data/consolidated-okf/nightly.log.

## Concepts
- OKF (Open Knowledge Format)
- AgentMemory indexing
- Data pipeline orchestration
- Idempotent data processing
- Kilo + Hermes integration

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 5 · Confidence: 1_
