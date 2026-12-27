---
type: FileRead
title: CLI server daemon management functions read
description: Reading cli.py lines 63-132 showing start/stop/restart server daemon functions
resource: agentmemory://observation/obs_muwpqnom_2e5e3dbec36d
tags: ["subprocess daemon management", "PID file process control", "Web UI server lifecycle", "fileread"]
timestamp: 2026-10-06T13:27:11.972142+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 4
confidence: 1
---
# Summary

Read the CLI module containing daemon lifecycle functions for the ImgTagPlus Web UI. The functions start, stop, and restart a background server.py process on port 5000, managing its PID in a file for recovery across shells and guarding against killing unrelated processes.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/cli.py
- Total lines: 394, file size: 13561 bytes; read offset 63-132, truncated
- start_server_daemon spawns server.py via subprocess.Popen with start_new_session=True
- Server runs on http://127.0.0.1:5000 with /health readiness endpoint
- PID persisted to PID_FILE for cross-shell process control and recovery
- stop_server_daemon sends SIGTERM then SIGKILL fallback, verifies process is ImgTagPlus before killing
- restart_server_daemon calls stop_server_daemon then sleeps 1 second

## Concepts
- subprocess daemon management
- PID file process control
- Web UI server lifecycle

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/cli.py`

_Importance: 4 · Confidence: 1_
