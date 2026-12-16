---
type: FileRead
title: Read imgtagplus/server.py
description: Examination of the FastAPI server implementation
resource: agentmemory://observation/obs_muq1mpg9_0416bea0ffa5
tags: ["FastAPI", "Server-Sent Events (SSE)", "Rate limiting", "Concurrency control", "Background jobs", "fileread"]
timestamp: 2026-10-01T21:25:39.794142+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 5
confidence: 1
---
# Summary

The file defines the core FastAPI server for the ImgTagPlus web UI. It manages job state, concurrency via locks, and provides real-time progress updates through SSE.

## Facts
- The server uses FastAPI and manages a single background tagging job at a time using a threading.Lock.
- Progress and logs are communicated to the frontend via Server-Sent Events (SSE).
- Implements a custom rate limiter using collections.deque for client IP tracking.
- Uses asyncio.Semaphore(5) to limit concurrent SSE connections.
- Includes a custom JobCancelledError inheriting from BaseException to avoid being caught by standard Exception handlers.

## Concepts
- FastAPI
- Server-Sent Events (SSE)
- Rate limiting
- Concurrency control
- Background jobs

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
