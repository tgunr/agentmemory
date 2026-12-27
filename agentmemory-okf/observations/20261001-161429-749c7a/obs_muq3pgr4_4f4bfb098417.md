---
type: FileRead
title: Read image serving and editable tag API code
description: Read /tmp/server_tag_section.txt for FastAPI image and taxonomy tag endpoints
resource: agentmemory://observation/obs_muq3pgr4_4f4bfb098417
tags: ["FastAPI image serving", "taxonomy tag API", "sidecar metadata", "stale content invalidation", "per-image locking", "rate limiting", "FileResponse", "fileread"]
timestamp: 2026-10-01T22:23:47.725806+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 3
confidence: 1
---
# Summary

The read exposed FastAPI helpers for serving images and managing editable image tags via sidecar metadata. Key behavior includes per-image locking, stale-content invalidation for derived tags and deletions, persistence of user-level tag state, and a taxonomy endpoint whose full implementation was not captured.

## Facts
- Read /tmp/server_tag_section.txt with limit 222; output was truncated after the beginning of the get_taxonomy implementation.
- get_image_file serves a single image to the same-origin frontend viewer, rate-limits by client IP at 200 requests and returns HTTP 429 when exceeded.
- Image path validation requires a non-empty path, existing file, and suffix in IMAGE_EXTENSIONS; missing path returns HTTP 400, missing file HTTP 404, unsupported type HTTP 400.
- The image response uses mimetypes.guess_type with fallback application/octet-stream and returns FileResponse.
- _require_image_file validates tag API paths and returns a resolved Path for existing files.
- _load_tag_state reads the sidecar under per-image lock from imgtagplus.metadata._get_image_lock; stale sidecars clear derived_tags and user_deletions and update file_hash, while user tags, overrides, and feedback persist across image content changes.
- _save_tag_state writes derived_tags, user_tags, user_deletions, user_overrides, and feedback_for_future_scans through write_tag_sidecar under the lock, then returns merge_tags(written).
- _tag_view merges tags and includes file_hash and sidecar_path in the effective tag view.
- @app.get("/api/taxonomy") async get_taxonomy is intended to return full axes, keys, labels, and precedence summary for the viewer, but the returned content was truncated before the response schema.

## Concepts
- FastAPI image serving
- taxonomy tag API
- sidecar metadata
- stale content invalidation
- per-image locking
- rate limiting
- FileResponse

## Files
- `/tmp/server_tag_section.txt`

_Importance: 3 · Confidence: 1_
