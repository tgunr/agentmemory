---
type: FileRead
title: Read server daemon management functions from cli.py
description: Lines 30-131 of ImgTagPlus CLI showing process control and config persistence
resource: agentmemory://observation/obs_mupthjae_4a2c55ea24e2
tags: ["server daemon management", "subprocess.Popen", "JSON config persistence", "PID file tracking", "uvicorn", "health check polling", "psutil process inspection", "fileread"]
timestamp: 2026-10-01T17:37:41.602926+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 3
confidence: 1
---
# Summary

The observation read a section of the ImgTagPlus CLI module responsible for managing a detached Web UI server daemon. It revealed functions for persisting server configuration (ffsa mode and sandbox directory) to a JSON state file, checking process liveness with psutil, spawning uvicorn via subprocess with custom environment variables, and polling a health endpoint to confirm readiness before reporting success.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py
- Functions observed: _normalize_server_config, _load_server_config, _save_server_config, _clear_server_config, _is_process_running, _is_imgtagplus_server_process, _wait_for_server_ready, start_server_daemon
- Server config persisted as JSON in STATE_FILE with ffsa (bool) and sandbox_dir (str|None) fields
- start_server_daemon spawns uvicorn via server.py using subprocess.Popen with PYTHONPATH set to parent directory
- Optional env vars IMGTAGPLUS_FFSA=1 and IMGTAGPLUS_SANDBOX_DIR passed to server process
- PID tracked via PID_FILE inside .imgtagplus directory; existing server checked by PID liveness and config match before restart
- _wait_for_server_ready polls a URL health endpoint with urllib, default 20 attempts at 0.25s delay
- _is_imgtagplus_server_process verifies cmdline contains both "imgtagplus" and "server.py"

## Concepts
- server daemon management
- subprocess.Popen
- JSON config persistence
- PID file tracking
- uvicorn
- health check polling
- psutil process inspection

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`

_Importance: 3 · Confidence: 1_
