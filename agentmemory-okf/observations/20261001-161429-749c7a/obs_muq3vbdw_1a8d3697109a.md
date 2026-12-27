---
type: FileRead
title: Read taxonomy/tag API routes in server.py
description: Lines 322-403 of imgtagplus/server.py
resource: agentmemory://observation/obs_muq3vbdw_1a8d3697109a
tags: ["FastAPI route handlers", "sidecar metadata", "per-image file locking", "stale-content cache invalidation", "IP rate limiting", "fileread"]
timestamp: 2026-10-01T22:28:20.704035+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 3
confidence: 1
---
# Summary

Read the taxonomy/editable-tag API section of server.py, revealing the sidecar state machine: per-image locking, stale-content invalidation that drops derived tags and deletions on image changes while preserving user tags/overrides/feedback, and FastAPI endpoints for /api/taxonomy and /api/tags with per-IP rate limiting. A shared _mutate_tags helper centralizes validation and write logic for tag mutation endpoints.

## Facts
- File read: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py, offset 322, limit 205
- _require_image_file validates path param, raises 400 if missing and 404 if not a file, returns resolved Path
- _load_tag_state reads sidecar under per-image lock; if file_hash mismatches current image hash, derived_tags and user_deletions are dropped while user tags, overrides, and feedback persist
- _save_tag_state writes sidecar under per-image lock and returns merge_tags(written)
- _tag_view returns merged effective tags plus file_hash and sidecar_path
- GET /api/taxonomy returns taxonomy summary with rate limit 100; GET /api/tags returns tags for one image with rate limit 200
- _mutate_tags is a shared write path validating, loading, mutating, and saving; mutate callback raises TaxonomyError (400) or HTTPException

## Concepts
- FastAPI route handlers
- sidecar metadata
- per-image file locking
- stale-content cache invalidation
- IP rate limiting

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 3 · Confidence: 1_
