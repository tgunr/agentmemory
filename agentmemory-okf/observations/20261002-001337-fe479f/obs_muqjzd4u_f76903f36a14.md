---
type: CommandRun
title: Read SSE stream endpoint implementation in server.py
description: Lines 696-756 of imgtagplus/server.py via sed
resource: agentmemory://observation/obs_muqjzd4u_f76903f36a14
tags: ["Server-Sent Events (SSE)", "FastAPI StreamingResponse", "async generator", "asyncio semaphore rate limiting", "commandrun"]
timestamp: 2026-10-02T05:59:23.452732+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

Read the SSE stream endpoint code that streams batched log and progress updates to the browser. The implementation uses an async generator with a semaphore for connection limiting, batched queue draining for logs and progress, idle heartbeats, and graceful handling of client disconnection via CancelledError.

## Facts
- Endpoint GET /api/stream returns StreamingResponse with media_type text/event-stream
- Uses _sse_semaphore to limit concurrent SSE connections, returns HTTP 429 if locked
- Event generator batches up to 50 log messages from log_queue per iteration
- Drains all progress_queue items, yielding type:progress events with current/total/filename/done/runtime_seconds/result_status/result_message fields
- Sends idle heartbeat when not processing and both queues are empty
- Implements exponential backoff sleep_interval from 0.1s capped at 1.0s when no data
- Catches asyncio.CancelledError on client disconnect and logs debug message

## Concepts
- Server-Sent Events (SSE)
- FastAPI StreamingResponse
- async generator
- asyncio semaphore rate limiting

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
