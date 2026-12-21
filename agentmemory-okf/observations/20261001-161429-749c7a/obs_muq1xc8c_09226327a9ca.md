---
type: FileRead
title: Read server.py /api/tag endpoint and worker launch logic
description: FastAPI backend for image tagging job control
resource: agentmemory://observation/obs_muq1xc8c_09226327a9ca
tags: ["FastAPI", "rate limiting", "background worker", "job lock", "progress queue", "job cancellation", "argparse.Namespace", "fileread"]
timestamp: 2026-10-01T21:33:55.881995+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 3
confidence: 1
---
# Summary

The read exposes the FastAPI job-control portion of server.py: health and /api/tag endpoints with rate limiting, validation, a single-job lock, queue draining, and a background worker wrapper around app_run. This shows how tagging requests are serialized and how progress and cancellation are managed.

## Facts
- Read lines 336-470 of server.py covering the /health and /api/tag FastAPI endpoints
- /health returns a JSON object with status ok for readiness checks
- /api/tag enforces a per-client IP rate limit of 10 via _check_rate_limit and returns HTTP 429 when exceeded
- Request fields parsed: input path, model_id default clip, threshold clamped 0-1 default 0.25, max_tags clamped 1-200 default 20, recursive bool, optional output_dir, accelerator, and overwrite bool
- Missing or nonexistent input path returns HTTP 400; concurrent job start returns HTTP 409 via _job_lock.acquire with blocking disabled
- On start, log and progress queues are drained, job marked started, _last_progress reset, and _stop_requested set False
- progress_callback updates _last_progress and enqueues the latest progress event with runtime_seconds, raising JobCancelledError when _stop_requested is set
- run_worker builds an argparse.Namespace with silent=True, continue_on_error=True, log_file=None, model_dir=None, and input_timeout=30, then calls app_run with the progress callback
- A non-zero app_run exit code sets worker_result status to failed

## Concepts
- FastAPI
- rate limiting
- background worker
- job lock
- progress queue
- job cancellation
- argparse.Namespace

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 3 · Confidence: 1_
