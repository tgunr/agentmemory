---
type: FileRead
title: Inspected imgtagplus server job worker and stream endpoint
description: imgtagplus/server.py lines 596-668 plus _is_processing and /api/stream definitions
resource: agentmemory://observation/obs_muqjz2m0_816c1b0bc412
tags: ["Server-Sent Events (SSE) streaming API", "background job worker with progress callback", "threading lock for single worker slot", "fileread"]
timestamp: 2026-10-02T05:59:09.812571+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

Read the server.py job worker implementation and streaming endpoint to understand how background image-tagging jobs are executed, how progress is streamed via SSE, and how job state/locking is managed. This matters because it reveals the architecture for async job processing and real-time progress delivery in the imgtagplus-fork project.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
- Lines 596-668 show run_worker() which invokes app_run() with a progress_callback that enqueues progress events to progress_queue
- progress_callback raises JobCancelledError if _stop_requested is True
- _is_processing() at line 95 returns _job_lock.locked() to check if the single worker slot is busy
- /api/stream endpoint defined at line 696 returns StreamingResponse with media_type text/event-stream at line 755
- run_worker sets worker_result status to completed, failed, stopped, or empty_scan based on exit code and cancellation

## Concepts
- Server-Sent Events (SSE) streaming API
- background job worker with progress callback
- threading lock for single worker slot

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
