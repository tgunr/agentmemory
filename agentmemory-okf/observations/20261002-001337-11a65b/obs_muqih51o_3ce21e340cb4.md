---
type: FileRead
title: Read tag state management functions in server.py
description: Lines 338-397 of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
resource: agentmemory://observation/obs_muqih51o_3ce21e340cb4
tags: ["sidecar file management", "stale-content detection via file hash", "per-image locking", "tag state persistence", "fileread"]
timestamp: 2026-10-02T05:17:13.544966+00:00
source: agentmemory
session_id: 20261002_001337_11a65b
importance: 5
confidence: 1
---
# Summary

Read lines 338-397 of server.py revealing three functions for managing image tag sidecars: _load_tag_state with stale-content hash validation, _save_tag_state that persists state under a per-image lock and rebuilds feedback artifacts, and _tag_view that produces a merged effective-tag view. The stale-content rule preserves user-generated data while discarding derived tags and deletions when image bytes change.

## Facts
- File has 776 total lines, 29043 bytes; read showed lines 338-397 (truncated)
- _load_tag_state reads sidecar under per-image lock and applies stale-content rules via file_hash comparison
- When stale, derived_tags and user_deletions are dropped; user tags, overrides, and feedback persist
- _save_tag_state writes sidecar under lock, regenerates feedback artifact, re-reads persisted payload, returns merge_sidecar result
- _tag_view loads tag state, merges sidecar, and adds file_hash and sidecar_path to the view
- Concurrency uses _get_image_lock(image_path) from imgtagplus.metadata

## Concepts
- sidecar file management
- stale-content detection via file hash
- per-image locking
- tag state persistence

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
