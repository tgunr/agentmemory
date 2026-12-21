---
type: FileRead
title: Sidecar load/save with stale-content handling
description: Read server.py lines 338-399 covering tag state helpers
resource: agentmemory://observation/obs_muqit7ot_67730c0bf22d
tags: ["Python sidecar metadata", "file hashing", "per-image locking", "stale content invalidation", "feedback artifact regeneration", "tag state merging", "fileread"]
timestamp: 2026-10-02T05:26:36.843351+00:00
source: agentmemory
session_id: 20261002_001337_11a65b
importance: 2
confidence: 1
---
# Summary

The server exposes tag-state helpers that load and persist per-image sidecars. Stale derived tags and deletions are invalidated when image bytes change, while user-authored metadata and overrides remain; saves rebuild feedback and re-read to return accurate merged state.

## Facts
- _load_tag_state(image_path: Path) reads the sidecar under per-image lock from imgtagplus.metadata._get_image_lock.
- Stale content is detected when sidecar file_hash exists and differs from compute_file_hash(image_path); stale derived_tags and user_deletions are cleared, while file_hash is updated.
- If no file_hash exists, it is set to the current image hash; user_tags, user_overrides, and feedback persist across content changes.
- _save_tag_state(image_path, sidecar) takes the same lock, computes or uses sidecar file_hash, rebuilds feedback via build_feedback_artifact with file_hash, user_tags, user_deletions, and user_overrides, then calls write_tag_sidecar with derived_tags, user_tags, user_deletions, user_overrides, feedback, and file_hash.
- After writing, _save_tag_state re-reads under the lock and returns merge_sidecar(persisted) so the response reflects disk state.
- _tag_view(image_path) loads sidecar, merges it, adds file_hash and sidecar_path=str(sidecar_path_for_image(image_path)).
- File is 776 lines and 29043 bytes; read range 338-399 was truncated, continuing with offset=400.

## Concepts
- Python sidecar metadata
- file hashing
- per-image locking
- stale content invalidation
- feedback artifact regeneration
- tag state merging

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 2 · Confidence: 1_
