---
type: FileRead
title: FastAPI /api/tag endpoint implementation in server.py
description: Lines 558-647 of imgtagplus/server.py handling tag job submission
resource: agentmemory://observation/obs_muq3w775_eab03768cf73
tags: ["FastAPI endpoint", "background worker", "job concurrency lock", "progress callback", "rate limiting", "fileread"]
timestamp: 2026-10-01T22:29:01.931486+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 6
confidence: 1
---
# Summary

Read the /api/tag endpoint in imgtagplus/server.py, which validates incoming tag requests, enforces rate limiting and single-job concurrency via a lock, then launches a background worker through app_run with progress tracking and cancellation support. The endpoint clamps threshold and max_tags to safe ranges and drains existing queues before marking a job as started.

## Facts
- Endpoint: POST /api/tag, async function start_tagging(request: Request)
- Rate limit: 10 requests per client IP via _check_rate_limit, returns 429 if exceeded
- Request parameters: input, model_id (default "clip"), threshold (0.0-1.0, default 0.25), max_tags (1-200, default 20), recursive, output_dir, accelerator, overwrite
- Validates input path exists, returns 400 for missing/invalid path
- Uses _job_lock to ensure only one tagging job runs at a time, returns 409 if job in progress
- Resets _stop_requested flag and drains log_queue/progress_queue before starting
- Defines progress_callback that enqueues progress to progress_queue and raises JobCancelledError if _stop_requested
- Constructs argparse.Namespace and calls app_run(args, progress_callback=progress_callback) in run_worker()
- Sets worker_result status to "completed" or "failed" based on exit code

## Concepts
- FastAPI endpoint
- background worker
- job concurrency lock
- progress callback
- rate limiting

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 6 · Confidence: 1_
