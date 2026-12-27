---
type: FileRead
title: Viewed server.py lines 221-380 showing FastAPI route handlers
description: imgtagplus-fork/imgtagplus/server.py API endpoints
resource: agentmemory://observation/obs_mupyyqmw_8435a1a76a75
tags: ["FastAPI route handlers", "REST API", "image gallery pagination", "rate limiting", "file serving", "fileread"]
timestamp: 2026-10-01T20:11:02.350393+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 5
confidence: 1
---
# Summary

Read lines 221-380 of server.py revealing the FastAPI backend routes for the image tagging application. The endpoints cover directory browsing, image gallery listing with pagination, individual image serving, model recommendations, system profiling, job status, and job stopping. Rate limiting and path validation are consistently applied.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
- Directory listing endpoint filters hidden files, adds parent ".." navigation, sorts directories first then by name lowercase
- /api/images lists images with pagination: offset default 0, limit default 60, max limit 120, returns total, has_more, recursive flag
- /api/image serves single image files via FileResponse with mimetype detection and IMAGE_EXTENSIONS suffix validation
- Rate limiting applied: /api/images limit 100, /api/image limit 200 via _check_rate_limit(client_ip, N)
- Additional endpoints: /api/models (get_model_recommendations), /api/system (get_profiler_summary), /api/status (_job_status_payload), /api/stop (checks _job_lock.locked())

## Concepts
- FastAPI route handlers
- REST API
- image gallery pagination
- rate limiting
- file serving

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
