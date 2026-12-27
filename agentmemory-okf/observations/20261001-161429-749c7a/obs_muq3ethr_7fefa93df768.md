---
type: FileRead
title: Read server.py image listing, file serving, and tag sidecar endpoints
description: FastAPI server.py lines 280 onward, with output truncated during tag-state writing code
resource: agentmemory://observation/obs_muq3ethr_7fefa93df768
tags: ["FastAPI", "image listing pagination", "rate limiting", "image sidecar metadata", "per-image locking", "stale content invalidation", "FileResponse", "fileread"]
timestamp: 2026-10-01T22:15:31.015889+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 3
confidence: 1
---
# Summary

The read covered FastAPI endpoints and helpers for browsing images, serving image bytes, and managing editable image tags in sidecar metadata. The key behavior is pagination and safe file serving plus content-hash-based invalidation of derived tags and deletions while preserving user edits and feedback.

## Facts
- Directory listing endpoint validates that the requested path is a directory, clamps offset to at least 0 and limit to between 1 and 120, scans images with optional recursion, slices the requested page, and returns current_path, serialized image records, total count, offset, limit, has_more, and recursive flag.
- GET /api/image serves one image with client-IP rate limiting at 200 requests, returning HTTP 429 when exceeded; it requires a non-empty existing file path and an extension in IMAGE_EXTENSIONS, then guesses the media type and returns a FileResponse.
- Helper _require_image_file validates a tag-API path as an existing file and returns its resolved Path.
- _load_tag_state reads an image tag sidecar under a per-image lock and applies stale-content rules: if the sidecar file_hash differs from compute_file_hash, it clears derived_tags and user_deletions and refreshes file_hash; if no hash exists, it sets file_hash. The docstring states user tags, overrides, and feedback persist across content changes.
- _save_tag_state writes the sidecar under the per-image lock and returns a merged view, but the captured output was truncated inside the write_tag_sidecar call arguments.

## Concepts
- FastAPI
- image listing pagination
- rate limiting
- image sidecar metadata
- per-image locking
- stale content invalidation
- FileResponse

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 3 · Confidence: 1_
