---
type: file_edit
title: Add IMGTAGPLUS_DEFAULT_DIR env var for default directory in server.py
description: Patch applied to imgtagplus/server.py with lint status ok
resource: agentmemory://observation/obs_muvd4gmy_05ed14af5d5e
tags: ["environment variable configuration", "file picker default directory", "IMGTAGPLUS_DEFAULT_DIR", "file_edit"]
timestamp: 2026-10-05T14:46:14.838183+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 4
confidence: 1
---
# Summary

A patch was applied to server.py to allow an optional default starting directory for the file picker via the IMGTAGPLUS_DEFAULT_DIR environment variable. The new logic checks the env var first, then falls back to the existing FFSA/home or sandbox root behavior. Lint passed successfully.

## Facts
- Modified file: /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py
- Added env var check: os.environ.get("IMGTAGPLUS_DEFAULT_DIR")
- Falls back to Path.home() if FFSA_ENABLED else SANDBOX_ROOT when env var unset
- Comment notes optional start folder for picker (e.g. testing corpus)
- Patch succeeded; lint status ok

## Concepts
- environment variable configuration
- file picker default directory
- IMGTAGPLUS_DEFAULT_DIR

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py`

_Importance: 4 · Confidence: 1_
