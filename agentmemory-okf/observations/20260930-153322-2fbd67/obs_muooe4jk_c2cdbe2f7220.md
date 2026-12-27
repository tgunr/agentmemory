---
type: FileRead
title: Read tests/test_cli.py — daemon lifecycle tests
description: Unit tests for imgtagplus CLI server daemon start/restart logic
resource: agentmemory://observation/obs_muooe4jk_c2cdbe2f7220
tags: ["daemon lifecycle", "monkeypatch testing", "state persistence", "FFSA mode", "fileread"]
timestamp: 2026-09-30T22:27:18.270288+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 3
confidence: 1
---
# Summary

Read the CLI test suite covering daemon start/restart semantics. Tests verify that matching modes avoid restart, differing modes trigger stop plus respawn with correct environment, and restart preserves or overrides saved FFSA mode. State and PID files drive persistence.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus/tests/test_cli.py
- Tests start_server_daemon no-restart when requested mode matches saved state
- Tests start_server_daemon restarts and spawns new process when mode differs, setting IMGTAGPLUS_FFSA env var
- Tests restart_server_daemon preserves saved FFSA mode from state file by default
- Tests restart_server_daemon supports explicit target mode override
- State persisted as JSON in STATE_FILE with ffsa and sandbox_dir keys
- PID tracked in PID_FILE; process liveness checked via _is_process_running
- Monkeypatches cli module globals and subprocess.Popen for isolation

## Concepts
- daemon lifecycle
- monkeypatch testing
- state persistence
- FFSA mode

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/tests/test_cli.py`

_Importance: 3 · Confidence: 1_
