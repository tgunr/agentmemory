---
type: file_edit
title: Add incremental state persistence to okf_to_agentmemory.py
description: Atomic per-doc save prevents progress loss on killed runs
resource: agentmemory://observation/obs_mxu8b7sk_182c3a4c6df6
tags: ["incremental state persistence", "atomic file write", "crash recovery", "file_edit"]
timestamp: 2026-12-19T09:42:52.724893+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 5
confidence: 1
---
# Summary

Modified the OKF-to-AgentMemory indexer to persist state after every successfully indexed document instead of only at the end. A new atomic save_state helper writes to a temp file and os.replace's it into place, so a killed or interrupted run no longer loses progress or re-indexes everything next run. Syntax check passed.

## Facts
- Added save_state(state, path) helper using tmp file + os.replace for atomic writes
- save_state(new_state, args.state) now called after each successfully indexed doc (status 200/201)
- Final persist path replaced with save_state(new_state, args.state)
- File: /home/davec/.hermes/scripts/okf_to_agentmemory.py
- python3 -m py_compile passed; save_state defined at line 131, called at lines 238 and 250

## Concepts
- incremental state persistence
- atomic file write
- crash recovery

## Files
- `/home/davec/.hermes/scripts/okf_to_agentmemory.py`

_Importance: 5 · Confidence: 1_
