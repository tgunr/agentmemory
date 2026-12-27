---
type: FileRead
title: ImgTagPlus FastAPI server.py read
description: Read first 180 lines of the local web UI server module
resource: agentmemory://observation/obs_mupykmds_cd36602a2d09
tags: ["FastAPI Server-Sent Events", "threading.Lock job coordination", "IP rate limiting sliding window", "fileread"]
timestamp: 2026-10-01T20:00:03.661703+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 5
confidence: 1
---
# Summary

Read the top portion of server.py, revealing a FastAPI-based local web UI for ImgTagPlus that manages one concurrent tagging job, streams logs and progress via SSE to the frontend, enforces IP-based rate limiting, and coordinates job state with thread locks and queues.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
- Server uses FastAPI with uvicorn, mounts /static directory for static files
- Maintains a single background tagging job at a time using threading.Lock (_job_lock)
- Mirrors logs/progress to browser via Server-Sent Events with asyncio.Semaphore(5) concurrency limit
- Implements per-client-IP rate limiting with 10-second sliding window using collections.deque
- Defines JobCancelledError inheriting from BaseException to avoid being swallowed by except Exception handlers
- Imports from imgtagplus.app, logger, metadata, profiler, and scanner modules
- Tracks job timing state (_job_started_at, _job_started_monotonic, _last_job_runtime_seconds) under _job_state_lock
- Uses two queue.Queue instances (log_queue, progress_queue) each with maxsize 1000

## Concepts
- FastAPI Server-Sent Events
- threading.Lock job coordination
- IP rate limiting sliding window

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
