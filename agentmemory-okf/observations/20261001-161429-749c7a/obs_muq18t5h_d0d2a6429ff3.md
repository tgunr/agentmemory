---
type: FileRead
title: ImgTagPlus FastAPI server source read
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
resource: agentmemory://observation/obs_muq18t5h_d0d2a6429ff3
tags: ["FastAPI", "Server-Sent Events", "background job management", "threading locks", "rate limiting", "fileread"]
timestamp: 2026-10-01T21:14:51.409289+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 4
confidence: 1
---
# Summary

Read the server.py module for the ImgTagPlus web UI. The file defines a FastAPI app that manages one background tagging job at a time, exposes Server-Sent Events for frontend progress/log streaming, and includes per-IP rate limiting and job timing state. This is core infrastructure for the local web interface.

## Facts
- File implements a FastAPI web UI for local ImgTagPlus tagging workflow
- Keeps a single background tagging job alive at a time
- Mirrors logs and progress to browser via Server-Sent Events
- Uses threading locks (_job_lock, _job_state_lock) for job state and timing
- Includes rate limiting with 10-second window per client IP
- JobCancelledError inherits from BaseException to avoid being swallowed by app.run's except Exception handler
- Imports from imgtagplus.app, logger, metadata, profiler, and scanner modules

## Concepts
- FastAPI
- Server-Sent Events
- background job management
- threading locks
- rate limiting

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 4 · Confidence: 1_
