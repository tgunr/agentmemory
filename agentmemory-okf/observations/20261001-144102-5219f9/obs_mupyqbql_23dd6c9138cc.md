---
type: FileRead
title: Read worker error handling and SSE stream endpoint in server.py
description: Lines 441-523 of imgtagplus server.py
resource: agentmemory://observation/obs_mupyqbql_23dd6c9138cc
tags: ["SSE streaming", "worker thread error handling", "async event generator", "semaphore connection limiting", "fileread"]
timestamp: 2026-10-01T20:04:29.800524+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 5
confidence: 1
---
# Summary

Read lines 441-523 of imgtagplus/server.py, revealing the worker thread's error/finally lifecycle and the /api/stream SSE endpoint. The worker captures exceptions, marks jobs finished, releases a job lock, and pushes done events; the SSE stream batches logs, drains progress updates, emits idle heartbeats, and uses a semaphore to cap concurrent connections at one.

## Facts
- Worker thread exception handler sets status to "failed", captures str(e), and logs "Worker crashed: {e}" via _enqueue_latest to log_queue
- Finally block resets global _stop_requested to False, calls _mark_job_finished(), releases _job_lock, and enqueues a "done" event with runtime_seconds, result_status, and result_message to progress_queue
- Worker is launched as a daemon thread; endpoint returns {"status": "started", "started_at": started_at}
- GET /api/stream SSE endpoint uses _sse_semaphore to limit concurrent connections, returning HTTP 429 when locked
- SSE event generator batches up to 50 log messages from log_queue, then drains all progress_queue items, yielding data: JSON lines
- Progress events include type, current, total, filename, done, runtime_seconds, result_status, result_message fields
- Idle heartbeat {"type": "idle"} is sent when no processing and both queues are empty; sleep interval adapts from 0.1 (active) to 1.0 (idle)

## Concepts
- SSE streaming
- worker thread error handling
- async event generator
- semaphore connection limiting

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
