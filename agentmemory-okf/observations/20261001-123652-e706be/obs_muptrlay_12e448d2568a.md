---
type: FileRead
title: Read server.py API endpoints
description: Examining FastAPI route implementations in imgtagplus/server.py
resource: agentmemory://observation/obs_muptrlay_12e448d2568a
tags: ["FastAPI", "rate limiting", "background workers", "file serving", "API design", "fileread"]
timestamp: 2026-10-01T17:45:30.773800+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

The user read the implementation of several FastAPI endpoints in the backend server. This provides visibility into how image serving, system status, job control, and the main tagging process are orchestrated.

## Facts
- /api/image serves single files with rate limiting and sandbox checks
- /api/models returns model recommendations via get_model_recommendations()
- /api/system returns system profile via get_profiler_summary()
- /api/stop signals a background job to stop using a global _stop_requested flag
- /api/tag initiates the tagging process with configurable parameters (model_id, threshold, max_tags, recursive, etc.)
- Rate limiting is implemented per client IP using _check_rate_limit

## Concepts
- FastAPI
- rate limiting
- background workers
- file serving
- API design

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
