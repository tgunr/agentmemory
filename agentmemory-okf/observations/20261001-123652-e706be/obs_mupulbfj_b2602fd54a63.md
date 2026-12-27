---
type: FileRead
title: Read server daemon lifecycle functions in cli.py
description: Lines 60-150 of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py
resource: agentmemory://observation/obs_mupulbfj_b2602fd54a63
tags: ["daemon process management", "PID file persistence", "health check polling", "subprocess detachment", "fileread"]
timestamp: 2026-10-01T18:08:37.659148+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

Read the server daemon management section of cli.py covering start, stop, and restart functions. These functions manage the ImgTagPlus Web UI as a detached subprocess, persist its PID for cross-shell control, persist runtime config, and verify readiness via an HTTP health check before reporting success.

## Facts
- start_server_daemon spawns server.py via subprocess.Popen with start_new_session=True and persists PID to PID_FILE
- Server health is checked at http://127.0.0.1:5000/health after startup
- stop_server_daemon sends SIGTERM, waits 1s, then falls back to SIGKILL if process still runs
- Server mode config (ffsa, sandbox_dir) is saved via _save_server_config and loaded via _load_server_config
- Environment variables IMGTAGPLUS_FFSA and IMGTAGPLUS_SANDBOX_DIR are passed to the server process
- restart_server_daemon reuses saved config when target ffsa/sandbox_dir arguments are None

## Concepts
- daemon process management
- PID file persistence
- health check polling
- subprocess detachment

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`

_Importance: 5 · Confidence: 1_
