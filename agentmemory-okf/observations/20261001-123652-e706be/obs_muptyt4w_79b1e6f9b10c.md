---
type: FileRead
title: Server daemon management in cli.py
description: Reading lines 95-181 of imgtagplus/cli.py showing start/stop/restart logic
resource: agentmemory://observation/obs_muptyt4w_79b1e6f9b10c
tags: ["Web UI server daemon", "subprocess.Popen process management", "PID file persistence", "health check endpoint", "process lifecycle management", "fileread"]
timestamp: 2026-10-01T17:51:07.516454+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 4
confidence: 1
---
# Summary

The observation shows Web UI server lifecycle management in imgtagplus/cli.py. The code starts a detached uvicorn server process, persists its PID and configuration, waits for a health endpoint to become ready, and can stop or restart the server safely by verifying the PID belongs to an ImgTagPlus server process before sending signals.

## Facts
- start_server_daemon spawns the Web UI server via subprocess.Popen running server.py
- PID is persisted to PID_FILE so later stop/restart commands can recover across shells
- Environment variables IMGTAGPLUS_FFSA and IMGTAGPLUS_SANDBOX_DIR are passed to the server process
- Server readiness is checked at http://127.0.0.1:5000/health
- stop_server_daemon sends SIGTERM, waits 1 second, then SIGKILL if still running
- start_new_session=True detaches the server process from the terminal
- Server script path resolved as Path(__file__).parent / "server.py"

## Concepts
- Web UI server daemon
- subprocess.Popen process management
- PID file persistence
- health check endpoint
- process lifecycle management

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`

_Importance: 4 · Confidence: 1_
