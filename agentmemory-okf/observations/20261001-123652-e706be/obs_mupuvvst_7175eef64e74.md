---
type: FileRead
title: Read test_cli.py for imgtagplus daemon tests
description: Tests for start_server_daemon and restart_server_daemon mode handling
resource: agentmemory://observation/obs_mupuvvst_7175eef64e74
tags: ["daemon lifecycle", "mode switching", "pytest monkeypatch", "subprocess Popen", "fileread"]
timestamp: 2026-10-01T18:16:50.618413+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 4
confidence: 1
---
# Summary

Read the CLI test suite covering daemon lifecycle and mode-switching logic. Tests verify that start_server_daemon skips spawning when the running process already matches the requested ffsa mode, restarts (stop + spawn) when modes differ, and that restart_server_daemon restores or overrides the saved mode.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_cli.py
- Tests start_server_daemon no-restart when mode matches existing running process
- Tests restart when selected ffsa mode differs from saved state
- Tests restart_server_daemon preserves saved ffsa mode from state file
- Tests restart_server_daemon supports explicit target mode override
- State file format: {"ffsa": bool, "sandbox_dir": null or path}
- Uses monkeypatch on cli.PID_FILE, cli.STATE_FILE, _is_process_running, subprocess.Popen

## Concepts
- daemon lifecycle
- mode switching
- pytest monkeypatch
- subprocess Popen

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_cli.py`

_Importance: 4 · Confidence: 1_
