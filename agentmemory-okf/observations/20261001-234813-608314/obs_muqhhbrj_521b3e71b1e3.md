---
type: FileRead
title: Read server.py taxonomy and tag API section
description: Lines 320-403 of imgtagplus server.py
resource: agentmemory://observation/obs_muqhhbrj_521b3e71b1e3
tags: ["FastAPI", "tag sidecar", "stale content detection", "per-image file lock", "rate limiting", "fileread"]
timestamp: 2026-10-02T04:49:22.637322+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 2
confidence: 1
---
# Summary

Read the taxonomy/editable-tag API portion of imgtagplus server.py, showing helper functions for image path validation, sidecar loading with stale-content hash comparison, sidecar saving under per-image locks, merged tag views, and two FastAPI GET endpoints (/api/taxonomy and /api/tags) with per-IP rate limiting. This is the core tag-management read path for the image tagger application.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
- Read offset 320, limit 120, covering lines 320-403+
- _require_image_file validates path param and raises HTTPException 400/404
- _load_tag_state applies stale-content rules: drops derived_tags and user_deletions when file_hash changes, persists user_tags/overrides/feedback
- _save_tag_state writes sidecar under per-image lock via _get_image_lock and returns merge_tags result
- GET /api/taxonomy returns taxonomy_summary() with rate limit 100
- GET /api/tags returns _tag_view for one image with rate limit 200
- _mutate_tags is a shared write path for validate/load/mutate/save (truncated)

## Concepts
- FastAPI
- tag sidecar
- stale content detection
- per-image file lock
- rate limiting

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 2 · Confidence: 1_
