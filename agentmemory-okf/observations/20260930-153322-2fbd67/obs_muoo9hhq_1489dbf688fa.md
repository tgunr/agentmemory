---
type: FileRead
title: Read ImgTagPlus CLI server daemon management code
description: imgtagplus/cli.py lines 22+, daemon PID/config lifecycle
resource: agentmemory://observation/obs_muoo9hhq_1489dbf688fa
tags: ["daemon process management", "PID file persistence", "psutil process verification", "health endpoint polling", "subprocess.Popen uvicorn server", "fileread"]
timestamp: 2026-09-30T22:23:41.772046+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 5
confidence: 1
---
# Summary

Read the ImgTagPlus CLI module to understand how the Web UI daemon is managed. The code persists a PID and server configuration (ffsa mode and sandbox directory) in temp files, verifies the running process with psutil, polls a health endpoint via urllib, and starts/stops the uvicorn server through subprocess.Popen. This matters because it defines the daemon lifecycle and mode-switching behavior used by the CLI.

## Facts
- PID_FILE and STATE_FILE live in tempfile.gettempdir() with names imgtagplus_server_{_PID_SUFFIX}.pid and .json
- _get_server_pid reads the PID file and returns None if missing or invalid
- _normalize_server_config produces a stable dict with ffsa (bool) and sandbox_dir (str or None)
- _load_server_config and _save_server_config persist server mode to STATE_FILE as JSON
- _is_process_running uses os.kill(pid, 0); _is_imgtagplus_server_process verifies via psutil that cmdline contains "imgtagplus" and "server.py"
- _wait_for_server_ready polls the health endpoint with urllib before reporting success
- start_server_daemon spawns uvicorn via subprocess.Popen from server.py, reuses or restarts the daemon based on existing PID and config match

## Concepts
- daemon process management
- PID file persistence
- psutil process verification
- health endpoint polling
- subprocess.Popen uvicorn server

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/cli.py`

_Importance: 5 · Confidence: 1_
