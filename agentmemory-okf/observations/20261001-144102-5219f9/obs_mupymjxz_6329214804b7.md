---
type: FileRead
title: Read ImgTagPlus FastAPI server.py
description: Local web UI server for background tagging jobs with SSE progress streaming
resource: agentmemory://observation/obs_mupymjxz_6329214804b7
tags: ["FastAPI Server-Sent Events", "threading.Lock job serialization", "per-IP rate limiting", "JobCancelledError BaseException pattern", "fileread"]
timestamp: 2026-10-01T20:01:33.811730+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 5
confidence: 1
---
# Summary

Read the server.py module for the ImgTagPlus FastAPI web UI. The server orchestrates a single concurrent tagging job, streams logs and progress to the frontend via SSE, enforces per-IP rate limiting, and tracks job timing state with thread-safe locks. This is the core backend bridging the UI to the imgtagplus tagging application.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
- FastAPI server titled "ImgTagPlus Web UI" serving static files from /static
- Maintains a single background tagging job at a time using _job_lock threading.Lock
- Mirrors logs/progress to browser via Server-Sent Events with asyncio.Semaphore(5) concurrency limit
- JobCancelledError inherits from BaseException (not Exception) to avoid being swallowed by app.run's except Exception handler
- Per-client-IP rate limiting with _RATE_LIMIT_WINDOW of 10 seconds
- Imports from imgtagplus.app, imgtagplus.logger, imgtagplus.metadata, imgtagplus.profiler, imgtagplus.scanner
- Uses queue.Queue(maxsize=1000) for log_queue and progress_queue

## Concepts
- FastAPI Server-Sent Events
- threading.Lock job serialization
- per-IP rate limiting
- JobCancelledError BaseException pattern

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
