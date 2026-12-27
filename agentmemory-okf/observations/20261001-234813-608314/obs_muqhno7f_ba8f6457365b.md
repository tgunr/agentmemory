---
type: file_edit
title: Added per-image thread locks to metadata.py
description: Concurrency safety for taxonomy sidecar read-modify-write operations
resource: agentmemory://observation/obs_muqhno7f_ba8f6457365b
tags: ["thread safety", "reentrant lock", "per-image serialization", "sidecar metadata concurrency", "file_edit"]
timestamp: 2026-10-02T04:54:18.697038+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 7
confidence: 1
---
# Summary

A patch was applied to metadata.py introducing per-image serialization locks to prevent interleaved read-modify-write operations on the taxonomy JSON sidecar during concurrent tag mutations and writes. The mechanism uses a guard lock for the lock dictionary and one re-entrant lock per resolved image path, so distinct images never contend while the same image is serialized across load/save paths within a single request.

## Facts
- Modified /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py via patch tool
- Added _IMAGE_LOCKS_GUARD (threading.Lock) to guard the _IMAGE_LOCKS dictionary
- Added _IMAGE_LOCKS dict mapping resolved image paths to threading.RLock instances
- Added _get_image_lock(image_path) function returning re-entrant lock keyed on resolved path
- RLock used because server load and save paths both acquire the same image lock within one request
- Path resolution via image_path.resolve() ensures symlinked/relative spellings share one lock
- Patch applied successfully, lint status ok, no errors reported

## Concepts
- thread safety
- reentrant lock
- per-image serialization
- sidecar metadata concurrency

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 7 · Confidence: 1_
