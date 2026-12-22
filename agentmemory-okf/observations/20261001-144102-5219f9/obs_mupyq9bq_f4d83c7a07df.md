---
type: FileRead
title: Read ImgTagPlus FastAPI server module
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
resource: agentmemory://observation/obs_mupyq9bq_f4d83c7a07df
tags: ["FastAPI", "Server-Sent Events", "background job queue", "rate limiting", "Python threading", "fileread"]
timestamp: 2026-10-01T20:04:26.673943+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 2
confidence: 1
---
# Summary

Read the server.py module for the ImgTagPlus web UI. It implements a FastAPI application that manages one background tagging job, streams logs and progress to the frontend via Server-Sent Events, enforces per-IP rate limiting, and tracks job runtime state with thread locks.

## Facts
- FastAPI server for the local ImgTagPlus web UI that runs a single background tagging job at a time
- Mirrors logs/progress to the browser via Server-Sent Events so the frontend stays simple and stateless
- JobCancelledError inherits from BaseException so it is not swallowed by the except Exception handler in app.run
- Uses log_queue and progress_queue with maxsize 1000 for inter-thread communication
- Rate limits per client IP using a deque with a 10-second window
- _sse_semaphore limits concurrent SSE connections to 5
- Mounts /static from the static directory next to server.py
- Imports from imgtagplus.app, logger, metadata, profiler, and scanner modules

## Concepts
- FastAPI
- Server-Sent Events
- background job queue
- rate limiting
- Python threading

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 2 · Confidence: 1_
