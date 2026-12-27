---
type: FileRead
title: Read CLI test file lines 75-114
description: /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_cli.py
resource: agentmemory://observation/obs_muptj0fi_8ca938861655
tags: ["pytest monkeypatching", "server daemon restart", "CLI testing", "状態ファイル", "state file", "fileread"]
timestamp: 2026-10-01T17:38:50.471711+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 3
confidence: 1
---
# Summary

Read lines 75-114 of test_cli.py, revealing tests for restart_server_daemon behavior. The tests verify that restart preserves saved server mode when called without arguments, and uses explicit target mode when arguments are provided. Both tests use pytest monkeypatching to capture stop/start daemon calls and disable sleep.

## Facts
- File contains two test functions: test_restart_server_daemon_preserves_saved_mode and test_restart_server_daemon_uses_explicit_target_mode
- Both tests monkeypatch cli.STOP_SERVER_DAEMON and cli.START_SERVER_DAEMON to capture call arguments
- Both tests monkeypatch cli.time.sleep to no-op to avoid real sleeping
- First test asserts restart uses saved ffsa=True state when no args passed: calls == [("stop", None, None), ("start", True, None)]
- Second test asserts restart uses explicit args ffsa=False and sandbox_dir="/tmp/custom-sandbox": calls == [("stop", None, None), ("start", False, "/tmp/custom-sandbox")]
- File size 4090 bytes, total 114 lines, read offset 75 limit 45, not truncated

## Concepts
- pytest monkeypatching
- server daemon restart
- CLI testing
- 状態ファイル
- state file

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_cli.py`

_Importance: 3 · Confidence: 1_
