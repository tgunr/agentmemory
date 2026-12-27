---
type: FileRead
title: Tag state helpers in server.py (_load/_save/_tag_view)
description: Lines 328-400 of imgtagplus/server.py
resource: agentmemory://observation/obs_muqk8cjo_0224d2fabad0
tags: ["sidecar persistence", "stale-content invalidation", "per-image locking", "feedback artifact", "fileread"]
timestamp: 2026-10-02T06:06:22.593475+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

Read the tag-state helper functions in server.py. They manage sidecar persistence with per-image locking, stale-content invalidation (derived tags/deletions dropped on content change while user tags persist), feedback artifact regeneration on save, and a merged view for API responses.

## Facts
- _require_image_file validates a path param and returns the resolved Path (400 if missing, 404 if not a file)
- _load_tag_state reads sidecar under per-image lock, applies stale-content rules: if file_hash changed, drops derived_tags and user_deletions but keeps user_tags/overrides/feedback, updates file_hash
- _save_tag_state writes sidecar under lock, regenerates feedback artifact via build_feedback_artifact, then re-reads persisted sidecar and returns merge_sidecar result
- _tag_view returns merged effective-tag view including file_hash and sidecar_path
- Uses _get_image_lock from imgtagplus.metadata for concurrency control

## Concepts
- sidecar persistence
- stale-content invalidation
- per-image locking
- feedback artifact

## Files
- `imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
