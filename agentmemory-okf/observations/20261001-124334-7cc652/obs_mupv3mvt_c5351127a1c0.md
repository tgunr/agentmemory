---
type: FileRead
title: Read imgtagplus CLI daemon management module
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py
resource: agentmemory://observation/obs_mupv3mvt_c5351127a1c0
tags: ["CLI daemon lifecycle management", "PID file process supervision", "subprocess.Popen detached server", "health endpoint polling", "fileread"]
timestamp: 2026-10-01T18:22:52.309880+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 4
confidence: 1
---
# Summary

Read the CLI module that manages the ImgTagPlus Web UI daemon lifecycle. It starts a detached uvicorn/server.py process, persists its PID to a temp file, polls a health endpoint, and provides stop/restart guards that validate the stored PID still belongs to an imgtagplus server process before signaling.

## Facts
- File defines CLI entry points for interactive manager and headless tagging mode
- PID file stored at tempdir/imgtagplus_server_{uid}.pid for cross-shell daemon recovery
- start_server_daemon spawns server.py via subprocess.Popen with start_new_session=True, PYTHONPATH set to package parent
- Server health checked at http://127.0.0.1:5000/health with up to 20 attempts of 0.25s delay
- _is_imgtagplus_server_process verifies cmdline contains both "imgtagplus" and "server.py" before signaling
- stop_server_daemon and restart logic governed by PID file existence and os.kill(pid, 0) liveness check

## Concepts
- CLI daemon lifecycle management
- PID file process supervision
- subprocess.Popen detached server
- health endpoint polling

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`

_Importance: 4 · Confidence: 1_
