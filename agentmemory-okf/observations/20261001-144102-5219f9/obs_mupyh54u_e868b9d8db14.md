---
type: FileRead
title: Read ImgTagPlus FastAPI server.py
description: First 280 lines of the local web UI backend
resource: agentmemory://observation/obs_mupyh54u_e868b9d8db14
tags: ["FastAPI", "Server-Sent Events (SSE)", "threading locks", "rate limiting", "background job processing", "fileread"]
timestamp: 2026-10-01T19:57:21.337636+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 2
confidence: 1
---
# Summary

Read the opening section of server.py, which implements a FastAPI backend for the ImgTagPlus web UI. It manages one background tagging job at a time, mirrors logs/progress to the frontend via SSE, and protects job state with threading locks and per-IP rate limiting.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
- FastAPI app titled "ImgTagPlus Web UI" with static files mounted at /static
- Maintains a single background tagging job at a time using _job_lock threading.Lock
- Streams logs and progress to browser via Server-Sent Events (SSE) with asyncio.Semaphore(5) concurrency cap
- Uses two queues (log_queue, progress_queue) each with QUEUE_MAXSIZE = 1000
- IP-based rate limiting with _RATE_LIMIT_WINDOW = 10 seconds stored in _rate_limits dict of deques
- JobCancelledError inherits from BaseException so it is not caught by except Exception handlers in app.run
- Imports from imgtagplus.app, logger, metadata, profiler, and scanner modules

## Concepts
- FastAPI
- Server-Sent Events (SSE)
- threading locks
- rate limiting
- background job processing

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 2 · Confidence: 1_
