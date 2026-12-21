---
type: FileRead
title: Tests for imgtagplus server daemon restart behavior
description: Read tests/test_cli.py covering daemon mode matching and restart logic
resource: agentmemory://observation/obs_muwdrh2z_f913d1683c1d
tags: ["pytest monkeypatch", "daemon process lifecycle", "CLI configuration persistence", "subprocess.Popen environment variables", "server readiness check", "fileread"]
timestamp: 2026-10-06T07:51:54.678791+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 3
confidence: 1
---
# Summary

The tests verify that the CLI server daemon avoids unnecessary restarts when the selected mode matches the saved configuration and restarts when it differs. They also verify that restart_server_daemon preserves the saved mode by stopping and restarting with the original ffsa setting and sandbox directory.

## Facts
- The file contains pytest-style tests for imgtagplus.cli server daemon startup and restart behavior.
- One test writes PID 123 and state {"ffsa": false, "sandbox_dir": null}, monkeypatches cli.PID_FILE and cli.STATE_FILE, stubs cli._is_process_running to return True, and makes cli.stop_server_daemon and cli.subprocess.Popen fail if called; it calls cli.start_server_daemon(ffsa=False) and asserts the PID and state files remain unchanged.
- Another test starts with state {"ffsa": false, "sandbox_dir": null} and calls cli.start_server_daemon(ffsa=True); it stubs _wait_for_server_ready to True, records stop calls, and replaces Popen with a fake that captures command, stdout, stderr, env, and start_new_session and returns SimpleNamespace(pid=456).
- That test asserts stop_server_daemon was called once, Popen was called once, spawned env has IMGTAGPLUS_FFSA=1 and IMGTAGPLUS_PORT set to str(cli.DEFAULT_SERVER_PORT), the PID file contains 456, and cli._load_server_config returns {"ffsa": True, "sandbox_dir": None, "port": cli.DEFAULT_SERVER_PORT}.
- A third test saves config with ffsa=True and sandbox_dir=None, patches stop_server_daemon and start_server_daemon to record calls, calls restart_server_daemon, and asserts the sequence is stop then start with True and None.
- The observation output was truncated after line 100 of tests/test_cli.py.

## Concepts
- pytest monkeypatch
- daemon process lifecycle
- CLI configuration persistence
- subprocess.Popen environment variables
- server readiness check

## Files
- `tests/test_cli.py`

_Importance: 3 · Confidence: 1_
