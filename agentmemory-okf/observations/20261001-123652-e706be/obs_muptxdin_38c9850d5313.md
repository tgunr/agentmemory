---
type: file_edit
title: Removed sandbox assertions from server.py job setup
description: Patch in /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py deletes two sandbox checks before job lock acquisition
resource: agentmemory://observation/obs_muptxdin_38c9850d5313
tags: ["sandbox validation", "path validation", "HTTPException handling", "job lock", "server.py", "file_edit"]
timestamp: 2026-10-01T17:50:00.620371+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 7
confidence: 1
---
# Summary

A patch removed sandbox validation for the input and output paths in the server job setup. This changes when path sandbox assertions run relative to the exclusive job lock and may affect security or path handling behavior.

## Facts
- Edited file: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
- Removed _assert_sandbox(input_path) and _assert_sandbox(output_dir) after the input path existence check and before _job_lock.acquire(blocking=False)
- Patch succeeded with lint status ok; diff shows only those two lines removed
- Flow now raises HTTPException 400 for invalid or non-existent input path, then returns HTTPException 409 if a tagging job is already in progress

## Concepts
- sandbox validation
- path validation
- HTTPException handling
- job lock
- server.py

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 7 · Confidence: 1_
