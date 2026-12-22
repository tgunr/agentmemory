---
type: Search
title: Search server.py tag state helpers
description: Taxonomy and editable-tag API in imgtagplus server.py
resource: agentmemory://observation/obs_muqigt6s_3d06b066d086
tags: ["tag sidecar", "stale-content handling", "per-image locking", "metadata merge", "Python HTTP validation", "search"]
timestamp: 2026-10-02T05:16:58.178710+00:00
source: agentmemory
session_id: 20261002_001337_11a65b
importance: 3
confidence: 1
---
# Summary

The search located server-side helpers for image tag persistence and validation: request validation, stale-aware sidecar loading, locked saving, and a merged effective-tag view. These details clarify how tag edits survive image content changes and how concurrent saves are serialized.

## Facts
- Searched /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py for def (_tag_view|_load_tag_state|_save_tag_state|_require_image_file|_get_image_lock) with content output and context 6; total_count was 49 and visible matches are under a Taxonomy / editable-tag API section starting at line 325.
- _require_image_file at lines 328-335 validates a tag API path and returns a resolved Path; it raises HTTPException 400 with detail Image path is required when path is empty and HTTPException 404 with detail Image does not exist when the path does not exist or is not a file.
- _load_tag_state at lines 338-359 reads a sidecar with stale-content rules: when image bytes changed since the sidecar was written, derived tags and deletions are dropped, while user tags, overrides, and feedback persist across content changes; it ensures sidecar file_hash is present or updated using compute_file_hash(image_path).
- _save_tag_state at lines 362-388 imports _get_image_lock from imgtagplus.metadata and writes the sidecar under the per-image lock; it uses the provided file_hash or compute_file_hash, regenerates the feedback artifact from the human edits being saved, re-reads with read_tag_sidecar under the same lock, and returns merge_sidecar(persisted).
- The save helper notes that write_tag_sidecar returns a path rather than the payload, so re-reading under the lock ensures the response reflects exactly what landed on disk.
- _tag_view at lines 391-397 loads the sidecar via _load_tag_state, merges it with merge_sidecar, adds file_hash from the sidecar and sidecar_path as str(sidecar_path_for_image(image_path)), and returns the merged effective-tag view including sidecar internals.

## Concepts
- tag sidecar
- stale-content handling
- per-image locking
- metadata merge
- Python HTTP validation

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 3 · Confidence: 1_
