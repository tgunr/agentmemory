---
type: FileRead
title: Read ImgTagPlus FastAPI server.py (lines 1-80 of 550)
description: Local ImgTagPlus web UI backend source inspection
resource: agentmemory://observation/obs_muq21mla_40bf0498d12c
tags: ["FastAPI server", "Server-Sent Events (SSE)", "background job processing", "rate limiting", "fileread"]
timestamp: 2026-10-01T21:37:15.916797+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 3
confidence: 1
---
# Summary

Read the first 80 lines of the ImgTagPlus FastAPI server module. The file establishes the web UI backend, including single-job execution locking, SSE-based log/progress streaming to the frontend, rate limiting, and custom exception handling for job cancellation. The read was truncated at line 80, so the remaining 470 lines contain route definitions and the main entry point not yet observed.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
- File size: 20464 bytes, total lines: 550; only lines 1-80 were returned (truncated)
- Server is a FastAPI app titled "ImgTagPlus Web UI" serving static files from a /static directory
- Keeps a single background tagging job alive at a time using _job_lock threading.Lock
- Mirrors logs/progress to the browser via Server-Sent Events with asyncio.Semaphore(5) concurrency limit
- Uses log_queue and progress_queue (queue.Queue, maxsize 1000) for log and progress streaming
- Implements per-client-IP rate limiting with a 10-second sliding window
- Defines JobCancelledError inheriting from BaseException so it is not swallowed by app.run's except Exception handler
- Imports from imgtagplus.app, logger, metadata, profiler, and scanner modules

## Concepts
- FastAPI server
- Server-Sent Events (SSE)
- background job processing
- rate limiting

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 3 · Confidence: 1_
