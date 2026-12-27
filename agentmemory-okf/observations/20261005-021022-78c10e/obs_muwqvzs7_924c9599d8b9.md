---
type: file_edit
title: Refactor start_server to resolve host/port from environment variables
description: imgtagplus/server.py
resource: agentmemory://observation/obs_muwqvzs7_924c9599d8b9
tags: ["Environment variable configuration", "FastAPI/uvicorn server binding", "Python type hints union syntax str | None", "Loopback-only binding", "IMGTAGPLUS_LOOPBACK", "file_edit"]
timestamp: 2026-10-06T13:59:20.547454+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 5
confidence: 1
---
# Summary

The start_server function was refactored to resolve its bind host and listen port from environment variables instead of hardcoded defaults. New helpers _server_host() and _server_port() support IMGTAGPLUS_LOOPBACK, IMGTAGPLUS_HOST, and IMGTAGPLUS_PORT, with a default port of 5002 to avoid clashing with AirPlay on port 5000. The edit introduced Pyright diagnostics because the str | None and int | None union type syntax requires Python 3.10 or newer.

## Facts
- Replaced start_server(host="127.0.0.1", port=5000) with start_server(host: str | None = None, port: int | None = None)
- Added _server_host() helper: IMGTAGPLUS_LOOPBACK=1 binds to 127.0.0.1, otherwise IMGTAGPLUS_HOST or 0.0.0.0
- Added _server_port() helper: IMGTAGPLUS_PORT env var, default 5002 (5000 clashes with AirPlay), warns on invalid int
- Lint status ok; Pyright reports errors that str | None / int | None union syntax requires Python 3.10+
- File modified: /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py

## Concepts
- Environment variable configuration
- FastAPI/uvicorn server binding
- Python type hints union syntax str | None
- Loopback-only binding
- IMGTAGPLUS_LOOPBACK

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
