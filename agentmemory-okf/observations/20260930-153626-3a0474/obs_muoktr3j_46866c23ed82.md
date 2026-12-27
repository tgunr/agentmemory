---
type: Error
title: Stale write blocked: test_server_origin.py
description: write_file refused to overwrite existing file without prior read
resource: agentmemory://observation/obs_muoktr3j_46866c23ed82
tags: ["stale write protection", "file safety", "error"]
timestamp: 2026-09-30T20:47:28.872701+00:00
source: agentmemory
session_id: 20260930_153626_3a0474
importance: 4
confidence: 1
---
# Summary

The write_file call was rejected because the target test file already exists and its current contents were never read in this task. To proceed, the file must be read in full (or patched via targeted edits) before writing.

## Facts
- Attempted to write full content to /Users/davec/Desktop/DXF/imgtagplus/tests/test_server_origin.py
- File already exists on disk but has not been read in this task
- Write was blocked to prevent overwriting unseen current content

## Concepts
- stale write protection
- file safety

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/tests/test_server_origin.py`

_Importance: 4 · Confidence: 1_
