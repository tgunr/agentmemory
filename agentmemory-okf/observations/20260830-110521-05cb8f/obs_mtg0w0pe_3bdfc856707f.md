---
type: file_edit
title: Wrap am_session value in canonical_am_id when registering existing memory
description: Patch applied to am_to_basic_memory.py around line 192
resource: agentmemory://observation/obs_mtg0w0pe_3bdfc856707f
tags: ["canonical_am_id", "session ID normalization", "am_to_basic_memory migration script", "file_edit"]
timestamp: 2026-08-30T16:27:30.574693+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 5
confidence: 1
---
# Summary

A patch modified am_to_basic_memory.py to wrap the am_session regex capture group with canonical_am_id() before registering it in the existing dictionary. This ensures session IDs are normalized when mapping to memory file paths. Lint passed successfully with no output errors.

## Facts
- Changed existing.setdefault(m.group(1), os.path.join(OUT_DIR, fn)) to existing.setdefault(canonical_am_id(m.group(1)), os.path.join(OUT_DIR, fn))
- File modified: /Users/davec/.hermes/scripts/am_to_basic_memory.py
- Lint status: ok, no errors reported
- Change normalizes am_session capture group before using it as a dictionary key

## Concepts
- canonical_am_id
- session ID normalization
- am_to_basic_memory migration script

## Files
- `/Users/davec/.hermes/scripts/am_to_basic_memory.py`

_Importance: 5 · Confidence: 1_
