---
type: FileRead
title: Read background worker logic in server.py
description: Lines 381-470 of imgtagplus server showing run_worker and SSE stream setup
resource: agentmemory://observation/obs_mupytpxm_fea9fb1482af
tags: ["background worker thread", "job queue and progress reporting", "Server-Sent Events (SSE)", "Python threading with daemon threads", "fileread"]
timestamp: 2026-10-01T20:07:08.165584+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 5
confidence: 1
---
# Summary

Observed the implementation of a background image-processing worker in server.py. The worker executes app_run with a progress callback, reports status through queues, handles cancellation and errors, and signals completion via a done event. An SSE endpoint follows for streaming logs/progress to clients.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
- run_worker() builds an argparse.Namespace with input, recursive, threshold, max_tags, silent, continue_on_error, model_id, output_dir, accelerator, overwrite, input_timeout=30
- Calls app_run(args, progress_callback=progress_callback) and maps exit code to worker_result status (failed/completed/empty_scan/stopped)
- Handles JobCancelledError (status stopped), generic Exception (status failed, logs error), and finally resets _stop_requested, releases _job_lock, enqueues done message
- Uses progress_queue and log_queue with _enqueue_latest for batched updates; worker runs in a daemon thread
- SSE stream endpoint defined at /api/stream starting line 470

## Concepts
- background worker thread
- job queue and progress reporting
- Server-Sent Events (SSE)
- Python threading with daemon threads

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
