---
type: FileRead
title: Read imgtagplus CLI entry points file
description: Path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py
resource: agentmemory://observation/obs_mupuik0n_65f0da046820
tags: ["CLI entry points", "server daemon management", "PID file tracking", "state persistence", "psutil process management", "health check polling", "fileread"]
timestamp: 2026-10-01T18:06:28.820416+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 3
confidence: 1
---
# Summary

Read the beginning of cli.py, which manages the ImgTagPlus Web UI server daemon lifecycle: PID tracking, config persistence in /tmp, process validation via psutil, and health-check polling. This reveals how the CLI controls server startup and state across restarts.

## Facts
- File defines CLI entry points for interactive manager and headless tagging mode
- PID_FILE and STATE_FILE stored in tempdir with uid suffix (e.g., imgtagplus_server_{uid}.pid/.json)
- Functions include _get_server_pid, _normalize_server_config, _load_server_config, _save_server_config, _clear_server_config
- start_server_daemon spawns detached Web UI server process and persists PID/config
- _is_imgtagplus_server_process verifies stored PID belongs to imgtagplus server.py via psutil cmdline check
- _wait_for_server_ready polls health endpoint with retries before reporting success
- Read output was truncated at 220 lines; full file not captured

## Concepts
- CLI entry points
- server daemon management
- PID file tracking
- state persistence
- psutil process management
- health check polling

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`

_Importance: 3 · Confidence: 1_
