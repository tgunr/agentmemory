---
type: file_edit
title: Added Taxonomy/editable-tag API to server.py
description: imgtagplus-fork FastAPI server — new tag management endpoints and helpers
resource: agentmemory://observation/obs_muq27hmk_dd9b0ff1f9f3
tags: ["FastAPI endpoints", "sidecar metadata", "stale-content invalidation", "per-image file lock", "rate limiting", "file_edit"]
timestamp: 2026-10-01T21:41:49.425608+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 6
confidence: 1
---
# Summary

A patch introduced a Taxonomy/editable-tag API section to the FastAPI server, including validation, sidecar load/save with stale-content handling, merged tag views, and read endpoints for taxonomy and per-image tags. A shared _mutate_tags write path was started but truncated. This matters because it adds user-editable tag persistence with content-change invalidation semantics.

## Facts
- Patch applied to /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
- Added helper functions: _require_image_file, _load_tag_state, _save_tag_state, _tag_view
- Added GET /api/taxonomy endpoint returning taxonomy_summary() with rate limit 100
- Added GET /api/tags endpoint returning effective tags for one image with rate limit 200
- Added async _mutate_tags shared write path with rate limit 60 (truncated in output)
- Stale-content rule: derived tags and user_deletions dropped when file_hash changes; user_tags, user_overrides, feedback persist
- All sidecar reads/writes use per-image lock via _get_image_lock from imgtagplus.metadata

## Concepts
- FastAPI endpoints
- sidecar metadata
- stale-content invalidation
- per-image file lock
- rate limiting

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 6 · Confidence: 1_
