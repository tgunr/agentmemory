---
type: CommandRun
title: Found _job_status_payload function definition and usage
description: grep in imgtagplus/server.py revealed job state snapshot function
resource: agentmemory://observation/obs_muqj917s_d6d6aaba4ef6
tags: ["SSE job status polling", "thread-safe state access with locks", "FastAPI async endpoint", "commandrun"]
timestamp: 2026-10-02T05:38:54.950345+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

A terminal grep command located the _job_status_payload function in imgtagplus/server.py. The function provides a frontend-facing snapshot of the current background job state, including processing status, start timestamp, and runtime. It is invoked at line 546, suggesting it serves an API endpoint for job status queries.

## Facts
- _job_status_payload() is defined at line 132 of imgtagplus/server.py
- Function returns dict with is_processing, started_at (ISO format), and runtime_seconds
- Function is called at line 546, likely as an API endpoint handler
- Uses _job_state_lock for thread-safe access to _job_started_at
- Falls back to _last_job_runtime_seconds when not currently processing

## Concepts
- SSE job status polling
- thread-safe state access with locks
- FastAPI async endpoint

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
