---
type: file_edit
title: Removed sandbox assertion in server.py directory endpoint
description: Patch edited /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
resource: agentmemory://observation/obs_muptxcmk_7bc93726fd78
tags: ["Python", "FastAPI HTTPException", "sandbox validation", "file system path handling", "file_edit"]
timestamp: 2026-10-01T17:49:59.465308+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 7
confidence: 1
---
# Summary

A patch removed the sandbox validation call from the directory handling path in server.py. The remaining checks still reject nonexistent paths and non-directories with HTTP 404 or 400 responses. This changes server behavior by allowing the endpoint to proceed without the previously called sandbox assertion.

## Facts
- Patched file: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
- Removed the call to _assert_sandbox(directory_path) after the directory_path.is_dir() check and before safe_offset = max(0, offset)
- Patch applied successfully with lint status ok and empty lint output

## Concepts
- Python
- FastAPI HTTPException
- sandbox validation
- file system path handling

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 7 · Confidence: 1_
