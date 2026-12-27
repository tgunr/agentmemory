---
type: FileRead
title: Read server.py API endpoints for directory and image serving
description: FastAPI backend: lines 221-313 of server.py
resource: agentmemory://observation/obs_mupytnyp_872726af6879
tags: ["FastAPI", "REST API", "file directory listing", "image serving", "rate limiting", "pagination", "FileResponse", "fileread"]
timestamp: 2026-10-01T20:07:05.613735+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 3
confidence: 1
---
# Summary

Read the FastAPI server.py file revealing directory browsing, image gallery listing with pagination, and single image serving endpoints. The code enforces rate limiting, path validation, and image extension filtering before serving files.

## Facts
- Directory listing endpoint (lines 221-242) returns current_path, items, and sandbox=False; skips hidden files, adds parent ".." navigation unless at home or root
- GET /api/images (lines 245-280) lists images with pagination; rate limit 100 req; safe_limit clamped 1-120; supports recursive scanning; returns total, offset, limit, has_more
- GET /api/image (lines 283-302) serves single image via FileResponse; rate limit 200 req; validates file exists, checks IMAGE_EXTENSIONS, guesses mimetype
- GET /api/models (lines 305-308) returns model recommendations from get_model_recommendations()
- GET /api/system (line 311) returns full system profile
- Uses _check_rate_limit(client_ip, limit) for rate limiting on image endpoints

## Concepts
- FastAPI
- REST API
- file directory listing
- image serving
- rate limiting
- pagination
- FileResponse

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 3 · Confidence: 1_
