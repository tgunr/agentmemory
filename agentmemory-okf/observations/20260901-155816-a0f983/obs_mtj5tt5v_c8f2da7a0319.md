---
type: FileRead
title: Read nightly OKF indexing script
description: Inspecting the automation pipeline for conversation consolidation and indexing
resource: agentmemory://observation/obs_mtj5tt5v_c8f2da7a0319
tags: ["OKF bundle", "AgentMemory indexing", "idempotent data processing", "conversation consolidation", "fileread"]
timestamp: 2026-09-01T21:09:04.095899+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 5
confidence: 1
---
# Summary

The user inspected the nightly automation script which manages the lifecycle of conversation data. This script consolidates Kilo and Hermes data, indexes it into AgentMemory, and prepares basic-memory notes for human readability.

## Facts
- Script location: ~/.hermes/scripts/nightly_okf_index.sh
- The process rebuilds a unified OKF bundle (Kilo + Hermes) using consolidate_conversations.py
- The bundle is indexed into AgentMemory via okf_to_agentmemory.py using content hashes for idempotency
- Session summaries are distilled into basic-memory notes via am_to_...mory.py
- Logs are stored in ~/data/consolidated-okf/nightly.log

## Concepts
- OKF bundle
- AgentMemory indexing
- idempotent data processing
- conversation consolidation

## Files
- `~/.hermes/scripts/nightly_okf_index.sh`
- `~/.hermes/scripts/consolidate_conversations.py`
- `~/.hermes/scripts/okf_to_agentmemory.py`

_Importance: 5 · Confidence: 1_
