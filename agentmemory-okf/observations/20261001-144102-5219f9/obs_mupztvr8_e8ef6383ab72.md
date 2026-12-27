---
type: FileRead
title: Read imgtagplus FastAPI server routes
description: Inspected imgtagplus/server.py lines 181-410 for SSE logging and gallery APIs
resource: agentmemory://observation/obs_mupztvr8_e8ef6383ab72
tags: ["FastAPI", "SSE logging", "XMP metadata", "image gallery pagination", "filesystem browsing", "rate limiting", "fileread"]
timestamp: 2026-10-01T20:35:15.322180+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 3
confidence: 1
---
# Summary

The command inspected the FastAPI backend that powers the image viewer and file picker, focusing on logging, serialization, and listing endpoints. The visible portion confirms the main routes and validation behavior, but the output was truncated before the remaining server.py lines could be reviewed.

## Facts
- Read /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py lines 181-410 with line numbers; tool output was truncated after line 265.
- Configured an SSEQueueHandler with formatter %(message)s and attached it to the imgtagplus logger at INFO level.
- Added a GET / route that serves static_dir/index.html as HTMLResponse or returns 404 if the file is missing.
- Added _serialize_image_record, which returns path, name, ISO modified_at from mtime, size_bytes, XMP tags from read_xmp_tags, tag_count, and xmp_exists using sidecar_path_for_image.
- Added GET /api/browse with optional path, starting at Path.home() when empty; it rate-limits per client IP at 100, returns 429 when exceeded, 404 for missing directories, and 403 for PermissionError, and returns current_path, non-hidden directory items plus a parent entry when not at home or root, and sandbox False.
- Added GET /api/images with path required, recursive boolean, offset default 0, and limit default 60; it also rate-limits at 100, returns 400 for missing path and 404 for missing directory, and is intended for the gallery/lightbox viewer.

## Concepts
- FastAPI
- SSE logging
- XMP metadata
- image gallery pagination
- filesystem browsing
- rate limiting

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 3 · Confidence: 1_
