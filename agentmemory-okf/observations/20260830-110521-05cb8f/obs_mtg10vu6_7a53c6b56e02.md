---
type: file_edit
title: Add am_to_basic_memory.py step to nightly_okf_index.sh
description: Extend nightly pipeline with distillation stage
resource: agentmemory://observation/obs_mtg10vu6_7a53c6b56e02
tags: ["nightly pipeline", "AgentMemory", "basic-memory", "idempotent distillation", "file_edit"]
timestamp: 2026-08-30T16:31:17.545655+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 5
confidence: 1
---
# Summary

The nightly OKF indexing script gained a third pipeline stage that runs am_to_basic_memory.py to distill AgentMemory session summaries into human-readable basic-memory notes. The stage is idempotent by am_session id and relies on the basic-memory daemon to pick up and index the generated notes, extending the pipeline beyond AM indexing.

## Facts
- File modified: /Users/davec/.hermes/scripts/nightly_okf_index.sh
- Added step 3 invoking python3 "$HOME/.hermes/scripts/am_to_basic_memory.py" with output appended to $LOG
- Step 3 distills AM session summaries into human-readable basic-memory notes
- Idempotent by am_session id; basic-memory daemon picks up and indexes the notes
- Final "echo exit=$?" preserved after the new step

## Concepts
- nightly pipeline
- AgentMemory
- basic-memory
- idempotent distillation

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 5 · Confidence: 1_
