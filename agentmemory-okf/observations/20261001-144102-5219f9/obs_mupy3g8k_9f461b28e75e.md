---
type: FileRead
title: Read imgtagplus/server.py
description: Examining the FastAPI server implementation
resource: agentmemory://observation/obs_mupy3g8k_9f461b28e75e
tags: ["FastAPI", "Server-Sent Events (SSE)", "Rate limiting", "Concurrency control", "Background jobs", "fileread"]
timestamp: 2026-10-01T19:46:42.543142+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 5
confidence: 1
---
# Summary

The user read the initial portion of the server implementation to understand how the backend manages background tasks, concurrency, and real-time updates via SSE. This file contains the core orchestration logic for the tagging jobs.

## Facts
- The server uses FastAPI to host a local web UI for ImgTagPlus.
- It maintains a single background tagging job at a time using a threading.Lock.
- Progress and logs are streamed to the frontend via Server-Sent Events (SSE).
- Implements basic rate limiting per client IP using a sliding window via collections.deque.
- Uses a custom JobCancelledError (inheriting from BaseException) to prevent accidental swallowing by generic exception handlers.

## Concepts
- FastAPI
- Server-Sent Events (SSE)
- Rate limiting
- Concurrency control
- Background jobs

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
