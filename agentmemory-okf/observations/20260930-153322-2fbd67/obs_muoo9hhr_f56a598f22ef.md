---
type: FileRead
title: Read start_server function in server.py
description: /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py lines 581-597
resource: agentmemory://observation/obs_muoo9hhr_f56a598f22ef
tags: ["FastAPI", "uvicorn", "web server startup", "environment variable configuration", "fileread"]
timestamp: 2026-09-30T22:23:41.771996+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 3
confidence: 1
---
# Summary

Read the tail end of server.py showing the start_server() function and module entry point. The function configures uvicorn to serve the FastAPI web UI, defaulting to 0.0.0.0 for LAN accessibility with environment variable overrides for host restriction. This is the application's server startup configuration.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py
- File contains 597 total lines, 22378 bytes
- start_server(host=None, port=5000) runs the FastAPI app under uvicorn for the web UI
- Default host binding is 0.0.0.0 (all interfaces/LAN reachable) unless IMGTAGPLUS_LOOPBACK=1 or IMGTAGPLUS_HOST env var is set
- IMGTAGPLUS_HOST and IMGTAGPLUS_LOOPBACK environment variables control host binding
- uvicorn.run is called with log_level="warning"
- if __name__ == "__main__": block calls start_server() with no arguments

## Concepts
- FastAPI
- uvicorn
- web server startup
- environment variable configuration

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py`

_Importance: 3 · Confidence: 1_
