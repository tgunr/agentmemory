---
type: FileRead
title: Tagging job execution logic in server.py
description: Read lines 590-679 of imgtagplus/server.py
resource: agentmemory://observation/obs_muqieyv2_56c1f3723bd0
tags: ["file reading", "job queue and locking", "progress callback", "error handling", "fileread"]
timestamp: 2026-10-02T05:15:32.218708+00:00
source: agentmemory
session_id: 20261002_001337_11a65b
importance: 5
confidence: 1
---
# Summary

Read a section of imgtagplus/server.py implementing the tagging job endpoint. It enforces single-job concurrency via _job_lock, validates input paths, runs app_run through a progress-cancelable worker, and handles completion, empty scans, cancellation, and crashes while releasing the lock in a finally block.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
- Offset: 590
- Validates input_path.exists(), raises HTTP 400 for invalid/non-existent paths
- Acquires _job_lock non-blocking; raises HTTP 409 if a tagging job is already in progress
- Drains log_queue and progress_queue before starting, marks job started via _mark_job_started()
- progress_callback checks global _stop_requested and raises JobCancelledError("Job stopped by user") if set
- run_worker() constructs argparse.Namespace with input, recursive, threshold, max_tags, model_id, output_dir, accelerator, overwrite, input_timeout=30, and calls app_run(args, progress_callback=progress_callback)
- Interprets exit_code != 0 as "failed", exit_code 0 with _last_progress["total"] == 0 as "empty_scan"
- Catches JobCancelledError as "stopped", generic Exception as "failed" with error log enqueued
- Finally block resets _stop_requested=False, calls _mark_job_finished(), and releases _job_lock

## Concepts
- file reading
- job queue and locking
- progress callback
- error handling

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
