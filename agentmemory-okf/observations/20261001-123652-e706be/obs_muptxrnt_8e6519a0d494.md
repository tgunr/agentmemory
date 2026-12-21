---
type: FileRead
title: Read CLI server-state helpers in imgtagplus cli.py
description: Inspected lines 40-89 of the ImgTagPlus CLI to understand persisted server mode and process checks.
resource: agentmemory://observation/obs_muptxrnt_8e6519a0d494
tags: ["Python CLI server config persistence", "JSON state file", "PID validation with psutil", "process readiness polling", "fileread"]
timestamp: 2026-10-01T17:50:18.947824+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 2
confidence: 1
---
# Summary

The read exposed helper functions for persisting and clearing CLI server mode, validating that a stored PID belongs to an ImgTagPlus server, and beginning a readiness check. These details are relevant to restart logic and avoiding signaling stale or unrelated processes.

## Facts
- The file is /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py, 462 total lines, 16634 bytes; read returned lines 40-89 and was truncated.
- _load_server_config reads STATE_FILE as JSON and returns None if the file is missing or parsing/read fails, then normalizes ffsa as a boolean and sandbox_dir from the payload.
- _save_server_config persists active server mode by serializing _normalize_server_config(ffsa=ffsa, sandbox_dir=sandbox_dir) to STATE_FILE.
- _clear_server_config deletes STATE_FILE if it exists.
- _is_process_running checks a PID with os.kill(pid, 0) and returns False on OSError.
- _is_imgtagplus_server_process uses psutil.Process(pid).cmdline(), joins the command line, and returns True only when it contains both "imgtagplus" and "server.py".
- _wait_for_server_ready is declared with a URL parameter and defaults to attempts=20 and delay=0.25.

## Concepts
- Python CLI server config persistence
- JSON state file
- PID validation with psutil
- process readiness polling

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`

_Importance: 2 · Confidence: 1_
