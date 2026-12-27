---
type: FileRead
title: Read ImgTagPlus FastAPI server.py header (lines 1-180)
description: Inspecting web UI server architecture, job lifecycle, and SSE/logging setup
resource: agentmemory://observation/obs_mupzr8sk_58dd494336f6
tags: ["FastAPI", "Server-Sent Events", "background job queue", "rate limiting", "BaseException vs Exception", "fileread"]
timestamp: 2026-10-01T20:33:12.256074+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 2
confidence: 1
---
# Summary

Read the opening of the FastAPI server to understand how tagging jobs and streaming progress are orchestrated. This reveals the concurrency and SSE design relevant to any future changes to job control or UI streaming behavior.

## Facts
- server.py defines a FastAPI app titled "ImgTagPlus Web UI" that serves a local web UI and mounts static files from a sibling static directory at /static.
- The server keeps a single background tagging job alive at a time and mirrors logs/progress to the browser via Server-Sent Events so the frontend can remain stateless.
- JobCancelledError inherits from BaseException (not Exception) specifically so it is not swallowed by the except Exception handler in app.run that absorbs per-callback errors.
- log_queue and progress_queue each use QUEUE_MAXSIZE = 1000; _sse_semaphore is an asyncio.Semaphore(5) limiting concurrent SSE streams.
- Rate limiting uses a per-client-IP deque with a _RATE_LIMIT_WINDOW of 10 seconds.
- Job start/runtime state is tracked with _job_started_at, _job_started_monotonic, _last_job_runtime_seconds and guarded by _job_state_lock; job slot busy state uses _job_lock.

## Concepts
- FastAPI
- Server-Sent Events
- background job queue
- rate limiting
- BaseException vs Exception

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 2 · Confidence: 1_
