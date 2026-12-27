---
type: FileRead
title: Read ImgTagPlus FastAPI server.py
description: Local web UI backend with background tagging and SSE progress
resource: agentmemory://observation/obs_muq02esa_8b1394f05ab8
tags: ["FastAPI", "Server-Sent Events", "background job", "rate limiting", "threading locks", "fileread"]
timestamp: 2026-10-01T20:41:53.239140+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 3
confidence: 1
---
# Summary

Read server.py from the ImgTagPlus fork to understand the local web backend architecture. The file shows how FastAPI coordinates a single tagging job, queues log/progress events for SSE, handles cancellation, and applies basic request rate limiting.

## Facts
- server.py is a FastAPI backend for the local ImgTagPlus web UI and mounts static files from a sibling static directory.
- It is designed to keep a single background tagging job active at a time and mirror logs/progress to the browser via Server-Sent Events.
- Log and progress queues use maxsize 1000, with an asyncio semaphore of 5 for SSE clients.
- JobCancelledError inherits from BaseException rather than Exception so it is not swallowed by an except Exception handler in app.run when a job stop is requested.
- Rate limiting is implemented per client IP using a 10-second window and deques of request timestamps.
- Job timing is tracked with locks and monotonic timestamps, including start time and last runtime seconds.

## Concepts
- FastAPI
- Server-Sent Events
- background job
- rate limiting
- threading locks

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 3 · Confidence: 1_
