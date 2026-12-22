---
type: FileRead
title: Read server.py API endpoints for image gallery
description: Lines 221-313 of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
resource: agentmemory://observation/obs_mupyq9bs_a77af700b0af
tags: ["FastAPI", "REST API endpoints", "image gallery", "rate limiting", "path traversal protection", "FileResponse", "pagination", "fileread"]
timestamp: 2026-10-01T20:04:26.674310+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 4
confidence: 1
---
# Summary

Read a portion of the FastAPI server.py file revealing the image gallery API endpoints. The code implements directory browsing, paginated image listing, single image serving with MIME type detection, and system/model info endpoints, all with rate limiting and path validation.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
- Lines 221-243 show directory listing with parent ("..") navigation, hidden file filtering, and PermissionError returning HTTP 403
- GET /api/images lists images with rate limit 100, validates path exists and is a directory, paginates with safe_offset/safe_limit (max 120), uses scan() function
- GET /api/image serves single image file with rate limit 200, validates file existence and extension against IMAGE_EXTENSIONS, returns FileResponse with MIME type detection
- GET /api/models returns model recommendations via get_model_recommendations()
- GET /api/system returns full system profile
- Client IP extracted from request.client.host for per-IP rate limiting; HTTPException used for 400/403/404/429 errors

## Concepts
- FastAPI
- REST API endpoints
- image gallery
- rate limiting
- path traversal protection
- FileResponse
- pagination

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 4 · Confidence: 1_
