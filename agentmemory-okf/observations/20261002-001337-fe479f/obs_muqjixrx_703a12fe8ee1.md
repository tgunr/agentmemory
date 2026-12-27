---
type: FileRead
title: Background worker and SSE/stop endpoints in server.py
description: imgtagplus-fork project, reading imgtagplus/server.py
resource: agentmemory://observation/obs_muqjixrx_703a12fe8ee1
tags: ["FastAPI", "SSE streaming", "background thread worker", "job queue", "argparse.Namespace", "fileread"]
timestamp: 2026-10-02T05:46:37.050676+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

Read sections of imgtagplus/server.py showing the background job worker implementation, the SSE stream endpoint with connection limiting, and the stop job endpoint. The worker runs in a daemon thread, manages job status through a shared result dict, and communicates via progress and log queues. The stop endpoint sets a global stop flag checked during processing.

## Facts
- run_worker() executes in a daemon thread via threading.Thread(target=run_worker, daemon=True)
- Worker builds argparse.Namespace with fields: input, recursive, threshold, max_tags, silent, continue_on_error, log_file, model_dir, model_id, output_dir, accelerator, overwrite, input_timeout=30
- Job execution calls app_run(args, progress_callback=progress_callback) and sets worker_result status to failed/completed/empty_scan/stopped
- Job lifecycle uses _job_lock, _stop_requested global flag, _mark_job_finished(), _current_runtime_seconds(), and _enqueue_latest for progress_queue/log_queue
- GET /api/stream raises HTTPException 429 when _sse_semaphore is locked (SSE connection limiting)
- POST /api/stop returns 409 if no job is running; otherwise sets _stop_requested = True and enqueues a WARNING log
- GET /health endpoint exists for local process readiness checks
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py

## Concepts
- FastAPI
- SSE streaming
- background thread worker
- job queue
- argparse.Namespace

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
