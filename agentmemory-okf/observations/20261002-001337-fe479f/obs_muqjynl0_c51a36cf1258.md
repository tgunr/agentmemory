---
type: CommandRun
title: Grep extracted _job_status_payload implementation
description: imgtagplus/server.py lines 132-160
resource: agentmemory://observation/obs_muqjynl0_c51a36cf1258
tags: ["SSE event queue", "thread-safe job state", "bounded queue with backpressure", "commandrun"]
timestamp: 2026-10-02T05:58:50.338385+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 4
confidence: 1
---
# Summary

A terminal grep command retrieved the _job_status_payload function and surrounding SSE queue management code from imgtagplus/server.py. The function builds a frontend-facing job state snapshot under a lock, while helper functions manage a bounded queue of SSE events with backpressure and drain semantics.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
- _job_status_payload() returns dict with keys: is_processing, started_at, runtime_seconds
- Function uses _job_state_lock for thread-safe access to _job_started_at and _last_job_runtime_seconds
- _enqueue_latest() drops oldest SSE payload when queue is full, preferring fresh UI state
- _drain_queue() discards queued SSE events so a new job starts with a clean stream

## Concepts
- SSE event queue
- thread-safe job state
- bounded queue with backpressure

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 4 · Confidence: 1_
