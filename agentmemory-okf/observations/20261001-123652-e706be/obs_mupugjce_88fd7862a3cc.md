---
type: FileRead
title: Read cli.py server daemon management functions
description: Lines 25-124 of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py
resource: agentmemory://observation/obs_mupugjce_88fd7862a3cc
tags: ["Python daemon process management", "PID file persistence", "psutil process verification", "ImgTagPlus Web UI server startup", "fileread"]
timestamp: 2026-10-01T18:04:54.633367+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 3
confidence: 1
---
# Summary

Read the server daemon control section of cli.py. It shows how ImgTagPlus persists a daemon PID and server configuration (ffsa, sandbox_dir), verifies process ownership with psutil, polls a health endpoint before reporting success, and starts the Web UI via subprocess.Popen on server.py. This is the core daemon lifecycle logic for the CLI.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py
- Functions read: _get_server_pid, _normalize_server_config, _load_server_config, _save_server_config, _clear_server_config
- _is_process_running uses os.kill(pid, 0) to check liveness
- _is_imgtagplus_server_process verifies cmdline contains "imgtagplus" and "server.py" via psutil
- _wait_for_server_ready polls a health endpoint with urllib, default 20 attempts at 0.25s delay
- start_server_daemon spawns uvicorn via subprocess.Popen on server.py, persists PID and config state
- Server config payload includes ffsa (bool) and sandbox_dir (str or None)
- PID_FILE and STATE_FILE are used for persistence; PID_FILE.parent is created with mkdir parents=True

## Concepts
- Python daemon process management
- PID file persistence
- psutil process verification
- ImgTagPlus Web UI server startup

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`

_Importance: 3 · Confidence: 1_
