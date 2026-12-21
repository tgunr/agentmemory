---
type: FileRead
title: Read start_server entrypoint in server.py
description: Lines 578-597 of /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py
resource: agentmemory://observation/obs_muol4dcp_a6a3b1a5156d
tags: ["uvicorn", "FastAPI app server startup", "environment variable configuration", "network binding to 0.0.0.0", "fileread"]
timestamp: 2026-09-30T20:55:44.277381+00:00
source: agentmemory
session_id: 20260930_153626_3a0474
importance: 5
confidence: 1
---
# Summary

Read the tail of server.py containing the start_server function and module entrypoint. This reveals how the web UI server is launched, including default LAN-accessible binding to 0.0.0.0 and environment-variable overrides for host and loopback restriction.

## Facts
- start_server() runs the FastAPI app under uvicorn on port 5000 by default
- Host defaults to 0.0.0.0 (all interfaces) unless IMGTAGPLUS_LOOPBACK=1, then 127.0.0.1
- IMGTAGPLUS_HOST environment variable can override the bind address
- Logging level for uvicorn is set to "warning"
- __main__ block calls start_server() directly
- File has 597 total lines, 22378 bytes

## Concepts
- uvicorn
- FastAPI app server startup
- environment variable configuration
- network binding to 0.0.0.0

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
