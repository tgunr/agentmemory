---
type: FileRead
title: Read server.py lines 250-319 showing directory listing and image API endpoints
description: imgtagplus-fork FastAPI server file browsing and image serving logic
resource: agentmemory://observation/obs_muqht4js_3a161ddb0d93
tags: ["FastAPI", "image gallery API", "pagination", "rate limiting", "path validation", "fileread"]
timestamp: 2026-10-02T04:58:33.157666+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 5
confidence: 1
---
# Summary

Read a portion of the FastAPI server.py file revealing the directory browser and image gallery API endpoints. The code shows sorted directory listing with hidden-file filtering, pagination for image listing with safety clamps, per-IP rate limiting, and image file serving with extension validation. The read was truncated at line 319 of 766.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py, 766 lines total, 28562 bytes
- Lines 250-261: directory iteration sorted by is_dir first then name.lower(), hidden files skipped, PermissionError returns HTTP 403
- Lines 264-299: GET /api/images endpoint lists images with pagination, rate limit 100 req/client, offset clamped >=0, limit clamped 1-120
- Lines 302-319: GET /api/image endpoint serves single image file, rate limit 200 req/client, validates file exists and suffix in IMAGE_EXTENSIONS
- Read was truncated at line 319; hint suggests continuing at offset=320

## Concepts
- FastAPI
- image gallery API
- pagination
- rate limiting
- path validation

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
