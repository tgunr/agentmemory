---
type: FileRead
title: Read server.py taxonomy and editable-tag API helpers
description: Lines 318-389 of 766 in imgtagplus/server.py; output truncated after line 389
resource: agentmemory://observation/obs_muq3lulu_00d6759c76d7
tags: ["FastAPI taxonomy API", "image metadata sidecar", "tag precedence and merge", "stale content invalidation", "per-file locking", "fileread"]
timestamp: 2026-10-01T22:20:59.054485+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 3
confidence: 1
---
# Summary

The read exposed the sidecar-backed tag API logic for stale-content handling and merged tag views. It matters because stale image content must not retain derived tags or user deletions, while user-owned tags, overrides, and feedback survive content changes.

## Facts
- Read lines 318-389 of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py; the file has 766 lines and 28499 bytes.
- _require_image_file validates a tag-API path: returns 400 when path is empty, 404 when the path is not an existing file, and otherwise returns the resolved Path.
- _load_tag_state reads a tag sidecar under the per-image lock; if the sidecar file_hash differs from compute_file_hash(image_path), it clears derived_tags and user_deletions and updates file_hash, while user_tags, user_overrides, and feedback_for_future_scans persist.
- _save_tag_state writes the sidecar under the same per-image lock using derived_tags, user_tags, user_deletions, user_overrides, and feedback_for_future_scans, then returns merge_tags(written).
- _tag_view merges tag state and adds file_hash and sidecar_path; /api/taxonomy provides axes, keys, labels, and precedence information for the editor UI and uses a rate limit of 100 per client IP, returning 429 when exceeded.

## Concepts
- FastAPI taxonomy API
- image metadata sidecar
- tag precedence and merge
- stale content invalidation
- per-file locking

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 3 · Confidence: 1_
