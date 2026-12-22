---
type: FileRead
title: Read imgtagplus CLI module for server daemon management
description: /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/cli.py
resource: agentmemory://observation/obs_muokhu94_317cad60b8ec
tags: ["CLI entry points", "server daemon management", "PID file persistence", "health endpoint polling", "fileread"]
timestamp: 2026-09-30T20:38:13.089819+00:00
source: agentmemory
session_id: 20260930_153626_3a0474
importance: 4
confidence: 1
---
# Summary

Read the CLI module responsible for spawning and controlling the ImgTagPlus Web UI server daemon. It persists PID and configuration state in temp files, validates running processes via psutil command-line inspection, and polls a health endpoint to confirm the server is ready before reporting success.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/cli.py
- Module provides CLI entry points for interactive manager and headless tagging mode
- Manages Web UI server daemon via PID file persistence in temp directory keyed by UID
- Functions include start_server_daemon, _get_server_pid, _load_server_config, _save_server_config, _is_imgtagplus_server_process
- Uses psutil to verify process ownership and urllib to poll a health endpoint before reporting readiness
- Persists server mode config (ffsa flag, sandbox_dir) to a JSON state file for restart reuse

## Concepts
- CLI entry points
- server daemon management
- PID file persistence
- health endpoint polling

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/cli.py`

_Importance: 4 · Confidence: 1_
