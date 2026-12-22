---
type: FileRead
title: Read server.py FastAPI endpoints lines 186-260
description: imgtagplus-fork server file read via read_file tool
resource: agentmemory://observation/obs_mupuf9r1_a36b3213e11f
tags: ["FastAPI routes", "rate limiting", "directory browsing", "XMP tag serialization", "fileread"]
timestamp: 2026-10-01T18:03:55.539199+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 4
confidence: 1
---
# Summary

Read the middle section of server.py showing FastAPI route handlers for the frontend index page, image record serialization, directory browsing, and image listing endpoints. The read was truncated at line 260, so the full list_images implementation was not captured.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
- Read lines 186-260 of 550 total lines; file size 20464 bytes; truncated, hint suggests offset=261 to continue
- GET / route serves static/index.html as HTMLResponse with 404 fallback
- _serialize_image_record() builds frontend image records using read_xmp_tags(), sidecar_path_for_image(), and file stat
- GET /api/browse lists directories under allowed root, excludes hidden items, returns sandbox: False
- GET /api/images lists images with path, recursive, offset, limit params; rate limit check returns 429 if exceeded
- Rate limiting uses _check_rate_limit(client_ip, 100) raising HTTPException 429 on failure

## Concepts
- FastAPI routes
- rate limiting
- directory browsing
- XMP tag serialization

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 4 · Confidence: 1_
