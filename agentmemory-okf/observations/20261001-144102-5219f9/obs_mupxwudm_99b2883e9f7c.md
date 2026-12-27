---
type: FileRead
title: Read ImgTagPlus FastAPI server module
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
resource: agentmemory://observation/obs_mupxwudm_99b2883e9f7c
tags: ["FastAPI server", "Server-Sent Events (SSE)", "background job management", "threading locks", "rate limiting", "fileread"]
timestamp: 2026-10-01T19:41:34.273614+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 5
confidence: 1
---
# Summary

Read the server.py module that powers the ImgTagPlus web UI. It sets up a FastAPI app with a single-worker background tagging job, SSE streaming for frontend log/progress, rate limiting per client IP, and job timing state. The file was read but output was truncated mid-function at _mark_job_finished.

## Facts
- File implements FastAPI server for local ImgTagPlus web UI with SSE-based log/progress streaming
- Keeps a single background tagging job alive at a time using threading locks (_job_lock, _job_state_lock)
- Exposes queues (log_queue, progress_queue maxsize 1000) for SSE communication to browser
- Imports from imgtagplus.app (run), metadata, profiler, scanner, logger modules
- Defines JobCancelledError inheriting BaseException to avoid being swallowed by per-callback error handlers
- Implements IP-based rate limiting with 10-second sliding window and SSE semaphore of 5
- Tracks job timing via _job_started_at, _job_started_monotonic, _last_job_runtime_seconds
- Mounts static files from server.py/static directory

## Concepts
- FastAPI server
- Server-Sent Events (SSE)
- background job management
- threading locks
- rate limiting

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
