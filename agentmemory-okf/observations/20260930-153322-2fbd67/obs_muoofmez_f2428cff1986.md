---
type: CommandRun
title: pytest test_cli.py failure: server config has unexpected port key
description: Ran in /Users/davec/Desktop/DXF/imgtagplus with ~/.venv/bin/python3
resource: agentmemory://observation/obs_muoofmez_f2428cff1986
tags: ["pytest", "server configuration", "test assertion failure", "ImgTagPlus", "commandrun"]
timestamp: 2026-09-30T22:28:28.089161+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 4
confidence: 1
---
# Summary

A pytest run on test_cli.py failed because cli._load_server_config() includes an unexpected 'port': 5002 key that the test does not expect. The test asserts the config equals {'ffsa': True, 'sandbox_dir': None} but receives an extra port entry. The pipeline exit code was 0 due to piping through tail, masking the real failure; the command should be re-run without the pipe to get the true exit code.

## Facts
- Test test_start_server_daemon_restarts_when_selected_mode_differs failed at tests/test_cli.py:73
- cli._load_server_config() returned {'ffsa': True, 'sandbox_dir': None, 'port': 5002}
- Test expected {'ffsa': True, 'sandbox_dir': None}; extra key 'port': 5002 caused AssertionError
- Command was piped through tail -25, so exit_code 0 is misleading; actual test run FAILED
- Captured stdout shows server started on http://127.0.0.1:5002 (PID 456)

## Concepts
- pytest
- server configuration
- test assertion failure
- ImgTagPlus

## Files
- `tests/test_cli.py`

_Importance: 4 · Confidence: 1_
