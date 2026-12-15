---
type: FileRead
title: Read nightly OKF indexing script
description: Inspecting the nightly cron job orchestration script
resource: agentmemory://observation/obs_mx3217mi_d0a78fab278a
tags: ["nightly indexing pipeline", "OKF bundle", "idempotent data processing", "AgentMemory indexing", "conversation consolidation", "fileread"]
timestamp: 2026-11-30T09:17:21.498950+00:00
source: agentmemory
session_id: local-6afcb5d19971e4cf412f4dea87b83ebf385dd02ae064fbf0299e9388344ca9bf
importance: 5
confidence: 1
---
# Summary

The user read the nightly indexing script to understand the pipeline for consolidating conversations from Kilo and Hermes, converting them to OKF format, and indexing them into AgentMemory. This script serves as the central orchestration for the nightly memory update process.

## Facts
- Script path: /Users/davec/.hermes/scripts/nightly_okf_index.sh
- The script rebuilds the unified OKF bundle (Kilo + Hermes) and indexes it into AgentMemory.
- It runs several Python scripts: consolidate_conversations.py, chatgpt_to_okf.py, abacus_to_okf.py, okf_to_agentmemory.py, and am_to_basic_memory.py.
- The process is designed to be idempotent, using content hashes and session IDs to skip unchanged data.
- Logs are written to $HOME/data/consolidated-okf/nightly.log

## Concepts
- nightly indexing pipeline
- OKF bundle
- idempotent data processing
- AgentMemory indexing
- conversation consolidation

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 5 · Confidence: 1_
