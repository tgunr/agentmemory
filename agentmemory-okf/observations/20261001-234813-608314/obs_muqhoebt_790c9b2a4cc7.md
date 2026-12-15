---
type: file_edit
title: Add merge_sidecar function to tags.py
description: Implementing sidecar dictionary resolution
resource: agentmemory://observation/obs_muqhoebt_790c9b2a4cc7
tags: ["sidecar pattern", "data adapter", "tag resolution", "API stability", "file_edit"]
timestamp: 2026-10-02T04:54:52.551192+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 5
confidence: 1
---
# Summary

The `merge_sidecar` function was added to `tags.py` to act as an adapter between on-disk sidecar data and the internal `merge_tags` logic. This ensures that API callers receive a consistent data structure regardless of whether tags are provided via keyword arguments or a persisted sidecar.

## Facts
- Added `merge_sidecar` function to handle persisted sidecar dictionaries.
- The function uses `merge_tags` to resolve derived, user, override, and deletion tags.
- Wraps the result in an {"axes": ...} dictionary to provide a stable API shape.

## Concepts
- sidecar pattern
- data adapter
- tag resolution
- API stability

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
