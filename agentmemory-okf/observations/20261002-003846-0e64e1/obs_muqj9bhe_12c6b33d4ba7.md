---
type: FileRead
title: Read tag-state management and API endpoints in server.py
description: imgtagplus server tag state, taxonomy, and tags endpoints
resource: agentmemory://observation/obs_muqj9bhe_12c6b33d4ba7
tags: ["sidecar tag state management", "file hash staleness detection", "per-image locking", "FastAPI rate-limited endpoints", "メタデータ同期 / metadata synchronization", "fileread"]
timestamp: 2026-10-02T05:39:08.254312+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 5
confidence: 1
---
# Summary

Read server.py lines 330-413 showing the tag persistence layer (_load_tag_state, _save_tag_state, _tag_view) and two FastAPI endpoints (/api/taxonomy, /api/tags). The stale-content rule in _load_tag_state invalidates derived tags and deletions when image bytes change while preserving user-authored data. _save_tag_state regenerates the feedback artifact on every write to keep it synchronized.

## Facts
- File read: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py, lines 330-413
- _load_tag_state reads sidecar under per-image lock; drops derived_tags and user_deletions if file_hash mismatches current image hash; preserves user_tags, overrides, feedback
- _save_tag_state writes sidecar under lock, regenerates feedback artifact via build_feedback_artifact, then re-reads persisted sidecar via read_tag_sidecar
- _tag_view merges sidecar via merge_sidecar, adds file_hash and sidecar_path from sidecar_path_for_image
- GET /api/taxonomy returns taxonomy_summary() with per-IP rate limit of 100
- GET /api/tags returns effective tags for one image with rate limiting (implementation truncated)

## Concepts
- sidecar tag state management
- file hash staleness detection
- per-image locking
- FastAPI rate-limited endpoints
- メタデータ同期 / metadata synchronization

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
