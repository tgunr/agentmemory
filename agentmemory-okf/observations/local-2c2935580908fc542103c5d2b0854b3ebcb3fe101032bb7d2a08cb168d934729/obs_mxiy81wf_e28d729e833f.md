---
type: CommandRun
title: Test suite run: 11 failures across 2 files
description: pytest executed via scripts/run_tests.sh in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mxiy81wf_e28d729e833f
tags: ["pytest", "test failure", "command exit code pipe", "commandrun"]
timestamp: 2026-12-11T12:15:01.023184+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A pytest suite was executed in ~/.hermes/hermes-agent covering 8 test files including project CLI, RPC, and session profile tests. The run produced 68 passing and 11 failing tests, with failures concentrated in tests/hermes_cli/test_projects_cli.py and tests/tui_gateway/test_projects_rpc.py. Because output was piped through head, exit_code 0 is misleading and the run must be treated as failed until re-run without piping.

## Facts
- 8 test files executed; 68 tests passed, 11 failed
- 2 of 8 files had failures: tests/hermes_cli/test_projects_cli.py and tests/tui_gateway/test_projects_rpc.py
- Duration: 30591ms (~30.6s)
- Failed tests include test_create_nested_project_and_reparent and 10 test_remote_scan_* / test_projects_rpc.py tests
- Exit code 0 is from the head pipeline command, not pytest; run should be treated as FAILED
- Hint: re-run without pipe to get real exit code; output auto-truncated and saved to file

## Concepts
- pytest
- test failure
- command exit code pipe

## Files
- `~/.hermes/hermes-agent/scripts/run_tests.sh`
- `tests/hermes_cli/test_projects_cli.py`
- `tests/tui_gateway/test_projects_rpc.py`

_Importance: 5 · Confidence: 1_
