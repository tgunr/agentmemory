---
type: file_edit
title: Update sidecar persistence logic in server.py
description: Implementing re-read of sidecar file under lock for consistency
resource: agentmemory://observation/obs_muqhoy25_1b1cc95212e9
tags: ["file locking", "sidecar files", "race conditions", "type safety", "Python type hinting", "file_edit"]
timestamp: 2026-10-02T04:55:18.123184+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 6
confidence: 1
---
# Summary

The edit ensures the server response reflects the actual state of the sidecar file on disk by re-reading it immediately after writing. However, a type error was introduced because `read_tag_sidecar` might return a `Path` which is incompatible with `merge_sidecar`'s expected input.

## Facts
- Modified `server.py` to re-read the tag sidecar using `read_tag_sidecar` after writing.
- The re-read occurs within the same `_get_image_lock(image_path)` context to ensure data consistency.
- Pyright diagnostic error detected: `merge_sidecar` expects a Mapping, but `persisted or written` could resolve to a `Path`.

## Concepts
- file locking
- sidecar files
- race conditions
- type safety
- Python type hinting

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 6 · Confidence: 1_
