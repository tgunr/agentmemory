---
type: FileRead
title: Read imgtagplus/server.py (FastAPI web UI server)
description: Single-job background tagging server with SSE progress/logs
resource: agentmemory://observation/obs_muwd76kp_c66b5ce60e8a
tags: ["FastAPI", "Server-Sent Events", "background job management", "thread-safe state", "rate limiting", "fileread"]
timestamp: 2026-10-06T07:36:07.940929+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 5
confidence: 1
---
# Summary

Inspected the FastAPI server powering the local ImgTagPlus web UI. It coordinates a single background tagging job, streams logs/progress via SSE, enforces rate limits and SSE concurrency, and tracks job timing state with thread-safe locks. Full file content was truncated.

## Facts
- File: imgtagplus/server.py; FastAPI app titled "ImgTagPlus Web UI"
- Imports app_run, DEFAULT_LOG_DIR, metadata, profiler, scanner (IMAGE_EXTENSIONS, scan)
- JobCancelledError subclasses BaseException (not Exception) to bypass per-callback error absorption
- Static assets served from imgtagplus/static at /static
- Two bounded queues (QUEUE_MAXSIZE=1000): log_queue and progress_queue
- Job state guarded by _job_lock (worker slot) and _job_state_lock (timing state)
- Timing state: _job_started_at, _job_started_monotonic, _last_job_runtime_seconds; _stop_requested flag
- SSE concurrency capped by asyncio.Semaphore(5) (_sse_semaphore)
- Per-IP rate limiter: 10-second window via _check_rate_limit(client_ip, limit)
- Helpers: _is_processing(), _mark_job_started(), _current_runtime_seconds(), _mark_job_finished()
- Output was truncated mid-file

## Concepts
- FastAPI
- Server-Sent Events
- background job management
- thread-safe state
- rate limiting

## Files
- `imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
