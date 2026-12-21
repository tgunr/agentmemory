---
type: FileRead
title: Read FastAPI server.py lines 295-369
description: imgtagplus-fork image tagging server API endpoints
resource: agentmemory://observation/obs_mupu6n5h_a10dc81d0e3d
tags: ["FastAPI", "REST API endpoints", "background job processing", "rate limiting", "file serving", "image tagging", "fileread"]
timestamp: 2026-10-01T17:57:13.009146+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

Read the middle section of server.py revealing the FastAPI application's route handlers. The file exposes REST endpoints for image serving, model listing, system profiling, job status, job stopping, health checks, and starting tagging jobs with rate limiting and concurrency control via _job_lock.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py, 550 total lines, 20464 bytes
- Lines 295-302: Image file serving with 404 for missing images, 400 for unsupported extensions, uses FileResponse and mimetypes
- GET /api/models returns model recommendations from get_model_recommendations()
- GET /api/system returns full profiler summary via get_profiler_summary()
- GET /api/status returns current tagging job status payload
- POST /api/stop sets _stop_requested=True if _job_lock is held, returns 409 if no job running
- GET /health returns simple readiness status ok
- POST /api/tag validates and launches background tagging job: rate limit (10 req), path existence check, job lock acquisition, clamps threshold (0-1) and max_tags (1-200)

## Concepts
- FastAPI
- REST API endpoints
- background job processing
- rate limiting
- file serving
- image tagging

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
