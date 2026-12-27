---
type: FileRead
title: Read server.py worker completion and SSE streaming logic
description: Lines 460-540 of imgtagplus/server.py showing job finalization and SSE event generator
resource: agentmemory://observation/obs_muptjggj_189c77149d74
tags: ["SSE streaming", "background worker thread", "job status state machine", "queue-based progress reporting", "fileread"]
timestamp: 2026-10-01T17:39:11.247317+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

Read the tail of the worker execution block and the SSE stream endpoint in server.py. The code handles job completion states (completed, empty_scan, stopped, failed), ensures lock cleanup and done-event enqueuing in a finally block, and streams batched log/progress updates to the browser via Server-Sent Events with connection limiting.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
- Worker result status set to "empty_scan" when completed with total progress == 0
- JobCancelledError sets status to "stopped" with message "Job stopped by user"
- Generic Exception sets status to "failed" and enqueues ERROR log "Worker crashed: {e}"
- finally block resets _stop_requested=False, marks job finished, releases _job_lock, and enqueues "done" progress event
- Daemon thread runs run_worker and returns {"status": "started", "started_at": started_at}
- GET /api/stream endpoint limits concurrent SSE connections via _sse_semaphore, returning 429 if locked
- SSE event_generator batches up to 50 log messages and drains progress_queue, sending logs before done events

## Concepts
- SSE streaming
- background worker thread
- job status state machine
- queue-based progress reporting

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
