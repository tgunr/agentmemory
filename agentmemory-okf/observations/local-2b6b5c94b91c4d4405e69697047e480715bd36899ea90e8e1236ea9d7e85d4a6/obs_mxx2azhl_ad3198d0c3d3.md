---
type: FileRead
title: Read nightly OKF index shell script
description: Post-tool-call hook output for read_file on nightly_okf_index.sh
resource: agentmemory://observation/obs_mxx2azhl_ad3198d0c3d3
tags: ["nightly batch pipeline", "idempotent indexing", "content hash dedup", "AgentMemory integration", "OKF bundle", "夜间批处理流水线", "fileread"]
timestamp: 2026-12-21T09:18:02.793429+00:00
source: agentmemory
session_id: local-2b6b5c94b91c4d4405e69697047e480715bd36899ea90e8e1236ea9d7e85d4a6
importance: 2
confidence: 1
---
# Summary

A post_tool_call hook returned the contents of a nightly Bash orchestration script that rebuilds the OKF bundle, runs external-platform adapters, indexes conversations into AgentMemory, and distills session summaries into basic-memory notes. The script is idempotent and logs all steps to a nightly log file. This was a routine read operation with no errors.

## Facts
- File path: /Users/davec/.hermes/scripts/nightly_okf_index.sh
- Script is 24 lines, 1094 bytes, not truncated, not binary
- Nightly job rebuilds unified OKF bundle (Kilo + Hermes) and indexes into AgentMemory idempotently
- Step 1 runs consolidate_conversations.py to rebuild bundle from live Kilo tasks + Hermes state.db
- Step 1b runs chatgpt_to_okf.py and abacus_to_okf.py as external-platform adapters with raw archive fallback
- Step 2 runs okf_to_agentmemory.py with --bundle flag, skipping unchanged items via content hash
- Step 3 runs am_to_basic_memory.py to distill AM session summaries into human-readable basic-memory notes, idempotent by am_session id
- All output is logged to $HOME/data/consolidated-okf/nightly.log
- Tool call succeeded with status ok, no error, duration 11 ms

## Concepts
- nightly batch pipeline
- idempotent indexing
- content hash dedup
- AgentMemory integration
- OKF bundle
- 夜间批处理流水线

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 2 · Confidence: 1_
