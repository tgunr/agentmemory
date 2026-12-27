---
type: FileRead
title: Read imgtagplus server.py (FastAPI backend)
description: First 150 lines of the web UI server module
resource: agentmemory://observation/obs_muq06fsu_fab539f39d2f
tags: ["FastAPI", "Server-Sent Events", "threading.Lock", "job state management", "fileread"]
timestamp: 2026-10-01T20:45:01.178005+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 4
confidence: 1
---
# Summary

Read the first 150 lines of the ImgTagPlus FastAPI server. It implements a single-job worker model with SSE mirroring of logs/progress, job cancellation via a BaseException subclass, per-IP rate limiting, and runtime tracking. Content was truncated before the full file completed.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
- FastAPI app titled "ImgTagPlus Web UI" with StaticFiles mounted at /static
- Single background tagging job managed via _job_lock threading.Lock
- JobCancelledError inherits BaseException to bypass per-callback except Exception in app.run
- Queues: log_queue and progress_queue with QUEUE_MAXSIZE=1000
- Rate limiting via _check_rate_limit with 10-second sliding window per client IP
- Job timing tracked with _job_started_at, _job_started_monotonic, _last_job_runtime_seconds under _job_state_lock
- Imports imgtagplus.app.run, metadata, profiler, scanner, logger modules
- Output truncated at line 106 mid-function

## Concepts
- FastAPI
- Server-Sent Events
- threading.Lock
- job state management

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 4 · Confidence: 1_
