---
type: FileRead
title: Read ImgTagPlus FastAPI server module
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py (truncated at line ~106)
resource: agentmemory://observation/obs_muq0ke2a_1fe4ffeedeaf
tags: ["FastAPI server", "Server-Sent Events", "background job management", "rate limiting", "Python threading", "fileread"]
timestamp: 2026-10-01T20:55:52.111900+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 3
confidence: 1
---
# Summary

Read the first ~106 lines of server.py, revealing the FastAPI application setup, job state management, SSE semaphore, rate limiter, and module imports. This establishes the server architecture for the ImgTagPlus web UI, including single-job execution and real-time progress streaming to the frontend.

## Facts
- FastAPI server for the local ImgTagPlus web UI; keeps one background tagging job alive at a time
- Mirrors logs/progress to browser via Server-Sent Events so the frontend stays simple and stateless
- Uses threading locks (_job_lock, _job_state_lock), asyncio.Semaphore(5) for SSE, and bounded queues (log_queue, progress_queue, maxsize 1000)
- Per-client-IP rate limiting with a 10-second sliding window stored in _rate_limits dict
- JobCancelledError inherits BaseException (not Exception) so it is not swallowed by app.run's per-callback error handler
- Imports from imgtagplus.app, logger, metadata, profiler, and scanner modules

## Concepts
- FastAPI server
- Server-Sent Events
- background job management
- rate limiting
- Python threading

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 3 · Confidence: 1_
