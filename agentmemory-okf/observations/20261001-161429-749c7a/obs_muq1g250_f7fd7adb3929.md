---
type: FileRead
title: Read imgtagplus/server.py FastAPI web server
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
resource: agentmemory://observation/obs_muq1g250_f7fd7adb3929
tags: ["FastAPI Server-Sent Events", "threading.Lock job concurrency", "per-IP rate limiting sliding window", "JobCancelledError BaseException pattern", "fileread"]
timestamp: 2026-10-01T21:20:29.645838+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 5
confidence: 1
---
# Summary

Read the FastAPI server module that powers the ImgTagPlus web UI. It manages a single concurrent tagging job, mirrors progress/logs to the browser via SSE, enforces per-IP rate limiting, and defines job lifecycle state helpers (_mark_job_started, _current_runtime_seconds, _mark_job_finished). This file is the bridge between the web frontend and the core tagging application.

## Facts
- FastAPI server for the local ImgTagPlus web UI with one background tagging job at a time
- Uses Server-Sent Events (SSE) with asyncio.Semaphore(5) to stream logs/progress to a stateless frontend
- JobCancelledError inherits BaseException so it is not swallowed by app.run's except Exception handler
- Concurrency controlled via _job_lock (threading.Lock), _job_state_lock, and queue.Queue instances capped at QUEUE_MAXSIZE=1000
- Rate limiting implemented per client IP with a 10-second sliding window via collections.deque
- Mounts static files from server.py's sibling static/ directory at /static
- Imports from imgtagplus.app, logger, metadata, profiler, and scanner modules

## Concepts
- FastAPI Server-Sent Events
- threading.Lock job concurrency
- per-IP rate limiting sliding window
- JobCancelledError BaseException pattern

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
