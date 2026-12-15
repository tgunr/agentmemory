---
type: FileRead
title: Read server.py entry point
description: Exploring the FastAPI server implementation
resource: agentmemory://observation/obs_muptne6e_95a52ad17148
tags: ["FastAPI", "Server-Sent Events (SSE)", "Rate limiting", "Background jobs", "Concurrency control", "fileread"]
timestamp: 2026-10-01T17:42:14.915610+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

The user read the main server file to understand the application architecture. The server manages stateful background jobs in a stateless-oriented web framework using locks and queues.

## Facts
- The server uses FastAPI to provide a web UI for ImgTagPlus.
- It implements a single background tagging job model using a threading lock.
- Progress and logs are mirrored to the browser via Server-Sent Events (SSE).
- Includes a custom JobCancelledError inheriting from BaseException to avoid being caught by general exception handlers.
- Implements basic rate limiting using a deque of timestamps per client IP.

## Concepts
- FastAPI
- Server-Sent Events (SSE)
- Rate limiting
- Background jobs
- Concurrency control

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
