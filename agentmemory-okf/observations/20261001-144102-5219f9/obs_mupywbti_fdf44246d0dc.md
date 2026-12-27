---
type: CommandRun
title: Read imgtagplus server.py routes and app/scanner modules
description: Terminal command printed server.py lines 221-380 plus full app.py and scanner.py from imgtagplus-fork
resource: agentmemory://observation/obs_mupywbti_fdf44246d0dc
tags: ["FastAPI", "REST API", "rate limiting", "pagination", "FileResponse", "background job locking", "commandrun"]
timestamp: 2026-10-01T20:09:09.842776+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 4
confidence: 1
---
# Summary

Read the imgtagplus Python backend source to understand its FastAPI routes for image listing, file serving, model recommendations, system info, job status, and job stopping. The output revealed rate limiting, pagination, extension validation, and background job locking patterns, but was truncated before showing the full stop_job implementation and the contents of app.py and scanner.py.

## Facts
- Project path: /Users/davec/Desktop/DXF/imgtagplus-fork
- Files read: imgtagplus/server.py (lines 221-380), imgtagplus/app.py, imgtagplus/scanner.py
- server.py defines FastAPI GET endpoints: /api/images, /api/image, /api/models, /api/system, /api/status
- /api/images lists images with rate limit 100, pagination offset/limit capped at 120, uses scan() and _serialize_image_record()
- /api/image serves image files with rate limit 200, validates against IMAGE_EXTENSIONS, returns FileResponse
- /api/models returns get_model_recommendations(); /api/system returns get_profiler_summary(); /api/status returns _job_status_payload()
- /api/stop POST endpoint begins checking _job_lock.locked() before output was truncated
- Command output was truncated after the start of stop_job handler

## Concepts
- FastAPI
- REST API
- rate limiting
- pagination
- FileResponse
- background job locking

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/scanner.py`

_Importance: 4 · Confidence: 1_
