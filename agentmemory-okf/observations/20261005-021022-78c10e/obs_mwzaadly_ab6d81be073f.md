---
type: FileRead
title: Read server.py startup and log download helpers
description: Lines 880-918 of /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py
resource: agentmemory://observation/obs_mwzaadly_ab6d81be073f
tags: ["FastAPI", "uvicorn startup", "environment configuration", "fileread"]
timestamp: 2026-11-27T17:57:21.382018+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 3
confidence: 1
---
# Summary

The read captured the tail of server.py, including log download behavior and environment-controlled uvicorn startup defaults. This confirms host/port overrides and the default port choice of 5002 to avoid AirPlay conflicts.

## Facts
- download_log() finds imgtagplus_*.log files in DEFAULT_LOG_DIR and returns the newest by modification time as a FileResponse.
- _server_host() returns 127.0.0.1 when IMGTAGPLUS_LOOPBACK=1, otherwise IMGTAGPLUS_HOST or 0.0.0.0.
- _server_port() returns IMGTAGPLUS_PORT as an integer, defaulting to 5002 and falling back to 5002 on invalid values.
- start_server() runs the FastAPI app with uvicorn, using resolved host/port and log_level warning.

## Concepts
- FastAPI
- uvicorn startup
- environment configuration

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py`

_Importance: 3 · Confidence: 1_
