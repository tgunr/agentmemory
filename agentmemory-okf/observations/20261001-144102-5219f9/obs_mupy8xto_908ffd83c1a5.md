---
type: FileRead
title: Read ImgTagPlus FastAPI server.py
description: Local web UI server with single tagging job and SSE progress
resource: agentmemory://observation/obs_mupy8xto_908ffd83c1a5
tags: ["FastAPI", "Server-Sent Events", "background job queue", "rate limiting", "exception handling", "ImgTagPlus", "fileread"]
timestamp: 2026-10-01T19:50:58.616085+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 3
confidence: 1
---
# Summary

The read inspected the FastAPI backend for ImgTagPlus's local web UI. Key design points are a single exclusive tagging job, queued log/progress streaming, SSE semaphore limiting, per-IP rate limits, and a custom cancellation exception that escapes generic exception handling. The output ended early in job timing finalization.

## Facts
- server.py defines a FastAPI app titled ImgTagPlus Web UI and mounts a StaticFiles directory at /static from the static folder next to the file.
- The server is designed to keep one background tagging job alive at a time and use _job_lock for worker-slot exclusivity; _is_processing returns whether that lock is held.
- It uses log_queue and progress_queue with QUEUE_MAXSIZE 1000 and an asyncio.Semaphore(5) for SSE clients.
- Rate limiting is per client IP via _rate_limits deques with a 10 second _RATE_LIMIT_WINDOW and _check_rate_limit.
- Job timing state includes _job_started_at, _job_started_monotonic, _last_job_runtime_seconds and _job_state_lock; helpers mark start/finish and compute runtime.
- JobCancelledError inherits BaseException rather than Exception so it is not swallowed by the except Exception handler in app.run that absorbs per-callback errors when the user requests a stop.
- Imports include app.run, DEFAULT_LOG_DIR, read_xmp_tags and sidecar_path_for_image, get_model_recommendations/get_profiler_summary, and scan/IMAGE_EXTENSIONS from imgtagplus.
- The read output was truncated inside _mark_job_finished, so later server.py contents were not observed.

## Concepts
- FastAPI
- Server-Sent Events
- background job queue
- rate limiting
- exception handling
- ImgTagPlus

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 3 · Confidence: 1_
