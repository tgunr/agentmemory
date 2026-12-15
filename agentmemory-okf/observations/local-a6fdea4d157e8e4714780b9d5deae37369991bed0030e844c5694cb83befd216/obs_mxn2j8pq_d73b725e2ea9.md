---
type: FileRead
title: Read nightly OKF indexing script
description: Inspecting /Users/davec/.hermes/scripts/nightly_okf_index.sh
resource: agentmemory://observation/obs_mxn2j8pq_d73b725e2ea9
tags: ["OKF (Open Knowledge Format)", "AgentMemory indexing", "Idempotent data pipelines", "Conversation consolidation", "basic-memory", "fileread"]
timestamp: 2026-12-14T09:26:46.238639+00:00
source: agentmemory
session_id: local-a6fdea4d157e8e4714780b9d5deae37369991bed0030e844c5694cb83befd216
importance: 5
confidence: 1
---
# Summary

The user examined the nightly maintenance script that manages the OKF (Open Knowledge Format) lifecycle. This script orchestrates conversation consolidation, platform adaptation, AgentMemory indexing, and summary distillation.

## Facts
- The script rebuilds the unified OKF bundle (Kilo + Hermes).
- It uses consolidate_conversations.py to merge live tasks and Hermes state.db.
- It runs platform adapters for ChatGPT and Abacus.
- It indexes the bundle into AgentMemory via okf_to_agentmemory.py.
- It distills AgentMemory session summaries into basic-memory notes via am_to_basic_memory.py.
- The process is idempotent and logs to $HOME/data/consolidated-okf/nightly.log.

## Concepts
- OKF (Open Knowledge Format)
- AgentMemory indexing
- Idempotent data pipelines
- Conversation consolidation
- basic-memory

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 5 · Confidence: 1_
