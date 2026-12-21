---
type: FileRead
title: Read stop and health endpoints in server.py
description: imgtagplus/server.py lines 358-375
resource: agentmemory://observation/obs_muol3s9e_fe3ce99770eb
tags: ["FastAPI endpoints", "background job control", "health check", "fileread"]
timestamp: 2026-09-30T20:55:16.944515+00:00
source: agentmemory
session_id: 20260930_153626_3a0474
importance: 5
confidence: 1
---
# Summary

Read lines 358-375 of imgtagplus/server.py, exposing the job cancellation endpoint that signals a running background job to stop after its current image and a lightweight health check endpoint returning ok status. This shows how the API exposes lifecycle control for background image processing jobs.

## Facts
- POST /api/stop sets global _stop_requested = True when _job_lock is held, otherwise returns HTTP 409 Conflict "No job is currently running"
- Stop endpoint enqueues a WARNING log "Stop signal received. Job will stop after completing current image..." and returns {"status": "stop_requested"}
- GET /health returns {"status": "ok"} as a simple readiness response for local process management
- File has 597 total lines and 22378 bytes; read was truncated, continuation offset is 376

## Concepts
- FastAPI endpoints
- background job control
- health check

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
