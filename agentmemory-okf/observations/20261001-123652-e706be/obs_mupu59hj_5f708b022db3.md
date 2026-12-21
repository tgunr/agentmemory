---
type: FileRead
title: Read imgtagplus CLI tests for server daemon lifecycle
description: /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_cli.py
resource: agentmemory://observation/obs_mupu59hj_5f708b022db3
tags: ["pytest monkeypatch mocking", "server daemon lifecycle", "PID file management", "ffsa mode configuration", "fileread"]
timestamp: 2026-10-01T17:56:08.642733+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

Read the test file for the imgtagplus CLI daemon management. The tests cover server start/restart logic including mode matching, mode changes requiring restart, preserved saved mode, and explicit target modes. This establishes expected behavior for the daemon lifecycle that any implementation changes must preserve.

## Facts
- File contains pytest tests for imgtagplus.cli module covering start_server_daemon and restart_server_daemon
- Tests use monkeypatch to mock PID_FILE, STATE_FILE, _is_process_running, stop_server_daemon, subprocess.Popen, and time.sleep
- Test "test_start_server_daemon_does_not_restart_when_mode_matches" verifies no restart when saved ffsa matches requested mode
- Test "test_start_server_daemon_restarts_when_selected_mode_differs" verifies stop+spawn when ffsa differs, sets IMGTAGPLUS_FFSA env to "1", writes new pid
- Test "test_restart_server_daemon_preserves_saved_mode" verifies restart uses saved ffsa=True from state file
- State file stores JSON config with ffsa boolean and sandbox_dir null fields

## Concepts
- pytest monkeypatch mocking
- server daemon lifecycle
- PID file management
- ffsa mode configuration

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_cli.py`

_Importance: 5 · Confidence: 1_
