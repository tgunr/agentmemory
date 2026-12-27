---
type: FileRead
title: Read server.py (FastAPI web UI server)
description: ImgTagPlus local web UI backend, truncated at ~106 lines
resource: agentmemory://observation/obs_mupzbjlb_c86ecbe7436c
tags: ["FastAPI", "Server-Sent Events", "background job management", "rate limiting", "fileread"]
timestamp: 2026-10-01T20:20:59.754814+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 4
confidence: 1
---
# Summary

Read the first ~106 lines of the ImgTagPlus FastAPI server. It defines the single-job worker model, SSE queues, rate limiting, and job timing helpers. Content was truncated, so endpoints and request handlers were not captured.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
- FastAPI app "ImgTagPlus Web UI"; serves static files from imgtagplus/static
- Keeps a single background tagging job at a time; mirrors logs/progress to browser via SSE
- Imports: app_run, DEFAULT_LOG_DIR, read_xmp_tags, sidecar_path_for_image, get_model_recommendations, get_profiler_summary, IMAGE_EXTENSIONS, scan
- JobCancelledError subclasses BaseException so it bypasses per-callback except Exception in app.run
- QUEUE_MAXSIZE=1000; log_queue and progress_queue; _job_lock and _job_state_lock threading locks
- _sse_semaphore = asyncio.Semaphore(5); _RATE_LIMIT_WINDOW=10s per client IP
- Job timing state: _job_started_at, _job_started_monotonic, _last_job_runtime_seconds, _stop_requested
- Helpers: _is_processing, _mark_job_started, _current_runtime_seconds, _mark_job_finished
- Output truncated mid-function at line 106

## Concepts
- FastAPI
- Server-Sent Events
- background job management
- rate limiting

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 4 · Confidence: 1_
