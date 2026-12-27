---
type: FileRead
title: Read FastAPI server endpoints for tagging job management
description: imgtagplus server.py lines 340+ showing /api/status, /api/stop, /health, /api/tag
resource: agentmemory://observation/obs_mupth6jh_0ac75101dd1d
tags: ["FastAPI endpoints", "background job processing", "rate limiting", "job locking with asyncio Lock", "sandbox path validation", "job cancellation via stop flag", "fileread"]
timestamp: 2026-10-01T17:37:25.078846+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

Read the imgtagplus FastAPI server code revealing the job control API: status check, stop signal, health check, and tag job launch with rate limiting, sandbox path assertions, job locking, and cancellable background worker execution. This shows the core concurrency and request validation patterns for the tagging service.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
- GET /api/status returns _job_status_payload() to check if tagging job is running
- POST /api/stop sets global _stop_requested=True if _job_lock is locked, else returns 409
- GET /health returns {"status": "ok"} for readiness checks
- POST /api/tag validates input path, rate limits client IP to 10, clamps threshold (0.0-1.0) and max_tags (1-200)
- /api/tag calls _assert_sandbox on input and output paths, acquires _job_lock non-blocking (409 if busy)
- /api/tag resets _stop_requested=False, drains log/progress queues, marks job started, launches background worker via run_worker()
- progress_callback raises JobCancelledError if _stop_requested is True, enqueues progress to progress_queue

## Concepts
- FastAPI endpoints
- background job processing
- rate limiting
- job locking with asyncio Lock
- sandbox path validation
- job cancellation via stop flag

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
