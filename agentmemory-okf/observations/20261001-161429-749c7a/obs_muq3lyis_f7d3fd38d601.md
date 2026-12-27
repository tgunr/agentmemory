---
type: FileRead
title: Read server.py API route handlers (lines 510-589)
description: FastAPI backend routes for models, system, status, stop, health, and tagging
resource: agentmemory://observation/obs_muq3lyis_f7d3fd38d601
tags: ["FastAPI", "REST API", "background job processing", "rate limiting", "asyncio lock", "fileread"]
timestamp: 2026-10-01T22:21:04.123698+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 5
confidence: 1
---
# Summary

Read the middle section of imgtagplus server.py, exposing FastAPI route definitions for system introspection, job control, and tagging job submission. The /api/tag endpoint performs input validation, rate limiting, and exclusive job locking before launching a background worker. This matters because it shows how the tagging workflow is orchestrated and gated.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py (766 total lines, 28499 bytes)
- Read offset 510, limit 80; showing lines 510-589, truncated, hint says use offset=590 to continue
- GET /api/models returns model recommendations from get_model_recommendations()
- GET /api/system returns full system profile via get_profiler_summary()
- GET /api/status returns _job_status_payload() for tagging job status
- POST /api/stop sets global _stop_requested=True and enqueues a WARNING log if job lock is held
- GET /health returns {"status": "ok"}
- POST /api/tag validates input path, rate limits (10 req), acquires non-blocking _job_lock, drains log/progress queues, marks job started
- POST /api/tag clamps threshold to [0.0, 1.0] and max_tags to [1, 200], defaults model_id="clip"

## Concepts
- FastAPI
- REST API
- background job processing
- rate limiting
- asyncio lock

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
