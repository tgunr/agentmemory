---
type: FileRead
title: Read imgtagplus server.py (lines 280-393): image serving + tag state helpers
description: server.py paginated scan endpoint, /api/image file serving, and sidecar tag-state loaders
resource: agentmemory://observation/obs_muq33j3z_3ef59cbf802f
tags: ["FastAPI", "sidecar metadata", "content-hash staleness", "rate limiting", "pagination", "fileread"]
timestamp: 2026-10-01T22:06:44.350127+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 5
confidence: 1
---
# Summary

Read a section of the FastAPI server implementing directory image pagination, single-file image serving, and taxonomy tag-state management. Tag state uses content-hash staleness to invalidate derived tags while preserving user-authored tags across image edits.

## Facts
- GET endpoint lists images from a directory via scan() with offset/limit (1-120) pagination, returning current_path, images, total, offset, limit, has_more, recursive
- GET /api/image serves a single image with per-IP rate limit (200), validates existence, extension in IMAGE_EXTENSIONS, returns FileResponse with guessed media type
- _require_image_file validates a tag-API path param and returns resolved Path
- _load_tag_state reads sidecar via read_tag_sidecar under per-image lock; if file_hash differs, drops derived_tags and user_deletions and recomputes hash; if no hash, sets it; user tags/overrides/feedback persist
- _save_tag_state writes sidecar via write_tag_sidecar under per-image lock and returns merged view

## Concepts
- FastAPI
- sidecar metadata
- content-hash staleness
- rate limiting
- pagination

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
