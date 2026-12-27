---
type: FileRead
title: Read server.py lines 295-359: image serving and tag state API
description: /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py
resource: agentmemory://observation/obs_muwpr510_3a2e29d92ab7
tags: ["FastAPI /api/image endpoint", "rate limiting", "path traversal protection", "sidecar metadata", "stale content rules", "fileread"]
timestamp: 2026-10-06T13:27:34.449272+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 4
confidence: 1
---
# Summary

Read a section of imgtagplus server.py containing the /api/image file-serving endpoint with rate limiting and path validation, plus taxonomy/tag helper functions. The tag state loader implements stale-content rules that invalidate derived tags and deletions when image bytes change while preserving user-authored tags and feedback.

## Facts
- File has 776 total lines; read offset 295, limit 65, showing lines 295-359
- GET /api/image endpoint serves a single image file with rate limit of 200 per client IP
- Endpoint validates path non-empty, file existence, is_file, and suffix against IMAGE_EXTENSIONS
- Uses resolved_path.suffix.lower() to reject unsupported image types (path traversal mitigation)
- Returns FileResponse with mimetypes.guess_type fallback to application/octet-stream
- _require_image_file validates tag-API path params and returns resolved Path
- _load_tag_state applies stale-content rules: if file_hash changed, drops derived_tags and user_deletions but keeps user tags, overrides, and feedback
- Uses _get_image_lock(image_path) for concurrency safety when reading sidecar

## Concepts
- FastAPI /api/image endpoint
- rate limiting
- path traversal protection
- sidecar metadata
- stale content rules

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py`

_Importance: 4 · Confidence: 1_
