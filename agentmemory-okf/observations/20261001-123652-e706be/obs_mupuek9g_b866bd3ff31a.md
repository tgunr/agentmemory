---
type: FileRead
title: Read imgtagplus CLI daemon tests
description: /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_cli.py
resource: agentmemory://observation/obs_mupuek9g_b866bd3ff31a
tags: ["pytest", "monkeypatch", "server daemon lifecycle", "FFSA mode", "imgtagplus CLI tests", "fileread"]
timestamp: 2026-10-01T18:03:22.512545+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 3
confidence: 1
---
# Summary

Read the first 100 lines of test_cli.py, which contains pytest tests for the imgtagplus CLI server daemon lifecycle. The tests cover daemon start behavior when mode matches or differs, and restart behavior preserving or overriding saved mode. This reveals the expected contract for start_server_daemon and restart_server_daemon in imgtagplus.cli.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_cli.py
- Tests use pytest monkeypatch and tmp_path fixtures to isolate PID_FILE and STATE_FILE
- test_start_server_daemon_does_not_restart_when_mode_matches asserts no Popen spawn and no stop when ffsa mode already matches saved state
- test_start_server_daemon_restarts_when_selected_mode_differs asserts stop is called, Popen spawns with IMGTAGPLUS_FFSA=1 env, pid file updated to 456, config saved as ffsa=True
- test_restart_server_daemon_preserves_saved_mode asserts restart calls stop then start with saved ffsa=True and sandbox_dir=None
- test_restart_server_daemon_uses_explicit_target_mode verifies restart with explicit target mode overrides saved state

## Concepts
- pytest
- monkeypatch
- server daemon lifecycle
- FFSA mode
- imgtagplus CLI tests

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_cli.py`

_Importance: 3 · Confidence: 1_
