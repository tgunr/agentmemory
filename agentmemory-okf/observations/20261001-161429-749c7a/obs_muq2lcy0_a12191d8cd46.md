---
type: FileRead
title: Read imgtagplus server.py image serving and tag state logic
description: Lines 300-384 of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
resource: agentmemory://observation/obs_muq2lcy0_a12191d8cd46
tags: ["FastAPI", "sidecar metadata", "stale content validation", "per-image locking", "fileread"]
timestamp: 2026-10-01T21:52:36.548543+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 4
confidence: 1
---
# Summary

The agent read lines 300-384 of server.py, revealing the image file serving endpoint and the taxonomy/tag API infrastructure. The code shows how sidecar metadata handles stale image content by invalidating derived tags while preserving user annotations, using per-image locks for concurrency safety.

## Facts
- get_image_file serves images with rate limiting (200 req), 404 for missing files, extension validation against IMAGE_EXTENSIONS, and returns FileResponse
- _load_tag_state applies stale-content rules: drops derived_tags and user_deletions when file_hash changes, but preserves user tags, overrides, and feedback across content changes
- _save_tag_state writes sidecar under per-image lock via _get_image_lock from imgtagplus.metadata and returns merge_tags(written)
- _tag_view returns merged effective tags with file_hash and sidecar_path metadata
- GET /api/taxonomy endpoint begins at line 384

## Concepts
- FastAPI
- sidecar metadata
- stale content validation
- per-image locking

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 4 · Confidence: 1_
