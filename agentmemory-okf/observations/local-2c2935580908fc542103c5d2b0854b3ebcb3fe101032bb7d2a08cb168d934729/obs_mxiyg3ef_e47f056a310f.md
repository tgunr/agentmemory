---
type: CommandRun
title: Test run failed: projects RPC round-trip test
description: Ran pytest in ~/.hermes/hermes-agent with nested_project_round_trips filter
resource: agentmemory://observation/obs_mxiyg3ef_e47f056a310f
tags: ["pytest", "test pipeline exit code trap", "integration testing", "commandrun"]
timestamp: 2026-12-11T12:21:16.215342+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A test command was executed against the hermes-agent codebase targeting project round-trip tests across three files. One test failed in tests/tui_gateway/test_projects_rpc.py while the other two files passed or had no matching tests. Because output was piped through grep/head, the reported exit code 0 is misleading — the actual pytest run failed and must be re-run without piping to obtain the real exit code and full failure output.

## Facts
- Command: scripts/run_tests.sh tests/tui_gateway/test_projects_rpc.py -k nested_project_round_trips tests/hermes_cli/test_projects_cli.py tests/hermes_cli/test_projects_db.py
- Result: [100.0% | 49/~49 | ✓0 | ✗1], 1 failed test in tests/tui_gateway/test_projects_rpc.py (3.4s)
- Summary line: 3 files, 0 tests passed, 1 failed; FAILED: 1 of 3 files (100% complete)
- Pipeline exit_code 0 came from head/grep, not pytest — run is FAILED despite exit code
- Duration: 12533ms, task_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729

## Concepts
- pytest
- test pipeline exit code trap
- integration testing

## Files
- `~/.hermes/hermes-agent/scripts/run_tests.sh`
- `tests/tui_gateway/test_projects_rpc.py`
- `tests/hermes_cli/test_projects_cli.py`
- `tests/hermes_cli/test_projects_db.py`

_Importance: 5 · Confidence: 1_
