---
type: CommandRun
title: Taxonomy/tag API sidecar logic in server.py
description: Terminal query of kanban DB and sed of server.py lines 320-400
resource: agentmemory://observation/obs_muqmfhtl_caff180eac38
tags: ["sidecar metadata", "stale content rules", "per-image locking", "feedback artifact", "derived tags vs user tags", "commandrun"]
timestamp: 2026-10-02T07:07:55.255281+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 5
confidence: 1
---
# Summary

Inspected the editable-tag API implementation in imgtagplus server.py. The sidecar logic distinguishes derived/user content: derived tags and deletions are invalidated when image bytes change (hash mismatch), while user tags, overrides, and feedback persist. All reads/writes are guarded by a per-image lock to prevent races.

## Facts
- Command queried comments for task_id t_f8d7ce26 (no output) and printed server.py lines 320-400
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
- Code covers Taxonomy / editable-tag API section
- _require_image_file validates path param, raises HTTPException 400 if missing, 404 if not a file
- _load_tag_state reads sidecar under per-image lock; when file_hash differs, derived_tags and user_deletions are dropped but user_tags, overrides, feedback persist
- _save_tag_state writes sidecar under lock, rebuilds feedback artifact via build_feedback_artifact, then re-reads and merges
- _tag_view returns merged effective-tag view including file_hash and sidecar_path

## Concepts
- sidecar metadata
- stale content rules
- per-image locking
- feedback artifact
- derived tags vs user tags

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
