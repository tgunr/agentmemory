---
type: FileRead
title: Read server.py job worker execution logic (lines 371-461)
description: imgtagplus server background job processing
resource: agentmemory://observation/obs_mupykqj1_9fc746eb1df5
tags: ["background job worker", "progress tracking", "job cancellation", "imgtagplus", "fileread"]
timestamp: 2026-10-01T20:00:09.033483+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 5
confidence: 1
---
# Summary

Read lines 371-461 of server.py showing the background job worker implementation. The code manages job execution via run_worker(), tracks progress through a callback that supports cancellation, reports results through progress_queue and log_queue, and ensures cleanup with _job_lock release in a finally block.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
- Lines 379-394 define progress_callback checking global _stop_requested and raising JobCancelledError if set
- Lines 396-455 define run_worker() which builds argparse.Namespace and calls app_run(args, progress_callback=progress_callback)
- Worker handles exit codes: non-zero = failed, zero = completed, empty scan if total == 0
- Exceptions caught: JobCancelledError (status stopped) and generic Exception (status failed, logged to log_queue)
- Finally block resets _stop_requested, calls _mark_job_finished(), releases _job_lock, and enqueues done message to progress_queue

## Concepts
- background job worker
- progress tracking
- job cancellation
- imgtagplus

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
