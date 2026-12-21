---
type: FileRead
title: Read server.py image API and tag state management
description: Lines 300-382 of imgtagplus server.py
resource: agentmemory://observation/obs_muqie49v_7ce83c1e7c70
tags: ["FastAPI endpoint", "FileResponse", "Rate limiting", "Sidecar file", "Stale content detection", "Per-image locking", "Tag state management", "fileread"]
timestamp: 2026-10-02T05:14:52.576514+00:00
source: agentmemory
session_id: 20261002_001337_11a65b
importance: 4
confidence: 1
---
# Summary

Read lines 300-382 of server.py, revealing the image file serving endpoint and tag state management logic. The GET /api/image endpoint enforces rate limiting, path validation, extension checks, and serves files via FileResponse. The tag functions implement stale-content sidecar logic where image content changes invalidate derived tags and deletions while preserving user tags, overrides, and feedback, all protected by per-image locks.

## Facts
- GET /api/image endpoint serves a single image file with rate limiting (200 requests per client IP)
- Endpoint validates path presence, file existence, supported image extensions (IMAGE_EXTENSIONS), and returns FileResponse with mimetypes.guess_type media type
- _load_tag_state applies stale-content rules: if sidecar file_hash differs from current image hash, derived_tags and user_deletions are dropped while user_tags, overrides, and feedback persist
- _save_tag_state writes the sidecar under a per-image lock from imgtagplus.metadata._get_image_lock and regenerates the feedback artifact from current sidecar contents
- Both _load_tag_state and _save_tag_state import _get_image_lock lazily from imgtagplus.metadata

## Concepts
- FastAPI endpoint
- FileResponse
- Rate limiting
- Sidecar file
- Stale content detection
- Per-image locking
- Tag state management

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 4 · Confidence: 1_
