---
type: Search
title: Search for server startup and configuration patterns
description: Grep for server lifecycle methods and environment variables
resource: agentmemory://observation/obs_muood7uz_16bfa25efb07
tags: ["daemon process", "environment variable configuration", "server lifecycle management", "TUI bindings", "search"]
timestamp: 2026-09-30T22:26:35.912149+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 5
confidence: 1
---
# Summary

The search identified how the server is initialized, managed as a daemon, and configured via environment variables. This mapping links the CLI, the TUI, and the underlying server logic.

## Facts
- Identified `start_server_daemon` and `restart_server_daemon` in `cli.py` and `tui.py`.
- Server configuration uses environment variables `IMGTAGPLUS_HOST` and `IMGTAGPLUS_PORT`.
- `server.py` implements `start_server(host=None, port=5000)` which checks `IMGTAGPLUS_HOST` via `os.environ.get`.
- TUI (`tui.py`) provides keyboard/button bindings to trigger server daemon restarts.

## Concepts
- daemon process
- environment variable configuration
- server lifecycle management
- TUI bindings

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/cli.py`
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py`
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/tui.py`
- `/Users/davec/Desktop/DXF/imgtagplus/tests/test_cli.py`

_Importance: 5 · Confidence: 1_
