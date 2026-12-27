---
type: FileRead
title: Read first 220 lines of imgtagplus/server.py
description: FastAPI server for local ImgTagPlus web UI with SSE log mirroring
resource: agentmemory://observation/obs_mupyyoje_e5e312d2b2f3
tags: ["FastAPI", "Server-Sent Events (SSE)", "background job management", "rate limiting", "fileread"]
timestamp: 2026-10-01T20:10:59.634541+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 3
confidence: 1
---
# Summary

Read the first 220 lines of imgtagplus/server.py, which implements a FastAPI server for the ImgTagPlus web UI. The server runs a single background tagging job at a time and mirrors logs/progress to the browser via Server-Sent Events. Key mechanisms include job state locking, rate limiting per client IP, and bounded queues for log/progress streaming.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
- FastAPI app mounts /static from server.py/static directory
- JobCancelledError inherits BaseException to avoid being swallowed by app.run's except Exception handler
- Uses threading.Lock (_job_lock, _job_state_lock) to manage single background tagging job
- log_queue and progress_queue are queue.Queue(maxsize=1000) for SSE mirroring
- _sse_semaphore = asyncio.Semaphore(5) limits concurrent SSE connections
- _check_rate_limit uses per-IP deque with 10-second window for rate limiting
- Imports from imgtagplus: app.run, logger.DEFAULT_LOG_DIR, metadata, profiler, scanner

## Concepts
- FastAPI
- Server-Sent Events (SSE)
- background job management
- rate limiting

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 3 · Confidence: 1_
