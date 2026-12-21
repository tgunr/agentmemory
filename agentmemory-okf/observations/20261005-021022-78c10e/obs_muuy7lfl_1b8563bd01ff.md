---
type: FileRead
title: Read ImgTagPlus FastAPI server implementation
description: /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py
resource: agentmemory://observation/obs_muuy7lfl_1b8563bd01ff
tags: ["FastAPI server", "Server-Sent Events (SSE)", "threading locks", "rate limiting", "JobCancelledError", "fileread"]
timestamp: 2026-10-05T07:48:46.778891+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 3
confidence: 1
---
# Summary

Read the ImgTagPlus FastAPI server source file. The server manages a single background tagging job at a time, mirrors logs and progress to the browser via SSE, and includes rate limiting, job timing state, and cancellation support through a custom BaseException subclass.

## Facts
- FastAPI server for the local ImgTagPlus web UI with single background tagging job support
- Uses Server-Sent Events (SSE) to stream logs/progress to the browser, keeping frontend stateless
- JobCancelledError inherits from BaseException (not Exception) to avoid being swallowed by app.run's except Exception handler
- Queue max size is 1000 for both log_queue and progress_queue
- Rate limiting uses a 10-second sliding window per client IP via collections.deque
- Job state is protected by _job_lock and _job_state_lock threading locks
- Static files served from server.py's sibling static/ directory via FastAPI StaticFiles
- Imports from imgtagplus.app, logger, metadata, profiler, and scanner modules

## Concepts
- FastAPI server
- Server-Sent Events (SSE)
- threading locks
- rate limiting
- JobCancelledError

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py`

_Importance: 3 · Confidence: 1_
