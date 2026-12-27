---
type: FileRead
title: Read test_cli.py lines 45-69 (daemon tests)
description: Testing CLI server daemon start/restart behavior
resource: agentmemory://observation/obs_mupvew3j_eccc57d73ec5
tags: ["pytest monkeypatch", "daemon lifecycle", "subprocess Popen", "fileread"]
timestamp: 2026-10-01T18:31:37.465573+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 3
confidence: 1
---
# Summary

Read a portion of test_cli.py covering daemon start/restart tests. The start test verifies subprocess.Popen is called once with env not containing IMGTAGPLUS_FFSA and pid file written as 456. The restart test begins by monkeypatching stop_server_daemon.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_cli.py
- Total lines: 75, file size: 2291 bytes
- Test start_server_daemon asserts popen called once, env lacks "IMGTAGPLUS_FFSA", pid_file contains "456"
- Test restart_server_daemon_bounces_through_stop_and_start patches stop_server_daemon to record "stop" calls
- fake_popen returns SimpleNamespace(pid=456)

## Concepts
- pytest monkeypatch
- daemon lifecycle
- subprocess Popen

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_cli.py`

_Importance: 3 · Confidence: 1_
