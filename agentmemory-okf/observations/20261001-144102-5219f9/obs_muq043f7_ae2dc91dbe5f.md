---
type: FileRead
title: Read server.py browse/image API handlers
description: FastAPI endpoints for directory browsing, image listing, and image retrieval in imgtagplus
resource: agentmemory://observation/obs_muq043f7_ae2dc91dbe5f
tags: ["FastAPI", "rate limiting", "directory browsing", "image pagination", "XMP sidecar metadata", "image gallery API", "fileread"]
timestamp: 2026-10-01T20:43:11.823284+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 2
confidence: 1
---
# Summary

The read covered server.py image metadata serialization and the main gallery APIs for browsing directories, listing images, and serving image files. The handlers enforce client rate limits and expose pagination and filesystem errors to the frontend. This clarifies the backend data shapes and behaviors used by the imgtagplus image viewer.

## Facts
- Read server.py lines 200-291 using limit 400 and offset 200; output truncated after the path validation in get_image_file.
- An image record serializer returns path, name, modified_at ISO timestamp, size_bytes, tags, tag_count, and xmp_exists by checking a sidecar path.
- GET /api/browse lists directories under an allowed root; empty path defaults to the user home, missing directories return 404, permission errors return 403, and dot-prefixed entries are hidden.
- GET /api/browse includes a parent entry named .. except at home or filesystem root and returns current_path, items, and sandbox false.
- GET /api/images requires a directory path, supports recursive listing, and paginates with offset and limit; limit defaults to 60 and is clamped to 1-120.
- GET /api/images returns current_path, serialized images, total, offset, limit, has_more, and recursive; has_more is true when the next offset remains below total.
- GET /api/image serves a single image file to the same-origin frontend and requires a path; it rate limits at 200 requests per client.
- Endpoints use _check_rate_limit per client IP and return HTTP 429 when exceeded.

## Concepts
- FastAPI
- rate limiting
- directory browsing
- image pagination
- XMP sidecar metadata
- image gallery API

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 2 · Confidence: 1_
