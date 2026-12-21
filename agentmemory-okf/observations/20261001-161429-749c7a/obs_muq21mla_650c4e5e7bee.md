---
type: FileRead
title: Read server.py API endpoint definitions (lines 244-323)
description: FastAPI backend routes for image listing, serving, models, system, and status
resource: agentmemory://observation/obs_muq21mla_650c4e5e7bee
tags: ["FastAPI route handlers", "image gallery API", "rate limiting middleware", "FileResponse static file serving", "fileread"]
timestamp: 2026-10-01T21:37:15.926667+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 5
confidence: 1
---
# Summary

Read a portion of the imgtagplus FastAPI server exposing gallery endpoints. The /api/images route validates and paginates directory contents with rate limiting, while /api/image serves individual files with MIME type detection. Supporting routes provide model recommendations, system profile, and job status. The read was truncated at line 323, mid-definition of POST /api/stop.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py, 550 total lines, 20464 bytes
- GET /api/images lists images in a directory with pagination (offset/limit, max limit 120) and rate limit 100 req/IP
- GET /api/image serves a single image via FileResponse after extension check against IMAGE_EXTENSIONS, rate limit 200 req/IP
- GET /api/models returns get_model_recommendations(); GET /api/system returns get_profiler_summary(); GET /api/status returns _job_status_payload()
- POST /api/stop begins at line 323 but was truncated; read hint suggests offset=324 to continue
- Directory path validation includes exists() and is_dir() checks before scanning

## Concepts
- FastAPI route handlers
- image gallery API
- rate limiting middleware
- FileResponse static file serving

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
