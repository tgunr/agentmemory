---
type: FileRead
title: Read lines 758-776 of imgtagplus/server.py
description: FastAPI log download endpoint and uvicorn server startup
resource: agentmemory://observation/obs_muqjdsrw_e358c278790e
tags: ["FastAPI endpoint", "FileResponse", "uvicorn", "fileread"]
timestamp: 2026-10-02T05:42:37.289982+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 2
confidence: 1
---
# Summary

A terminal command extracted lines 758-776 from imgtagplus/server.py, revealing a FastAPI endpoint that downloads the most recent CLI log file as a FileResponse. The same section contains the start_server function that launches the local web UI via uvicorn, guarded by an if __name__ == "__main__" block.

## Facts
- GET /api/logs/download endpoint returns the newest imgtagplus_*.log file from DEFAULT_LOG_DIR
- Log files are sorted by modification time (st_mtime); latest is served via FileResponse
- Returns HTMLResponse 404 if no log files are found
- start_server() runs the FastAPI app under uvicorn on default host 127.0.0.1 port 5000
- __main__ block calls start_server()

## Concepts
- FastAPI endpoint
- FileResponse
- uvicorn

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 2 · Confidence: 1_
