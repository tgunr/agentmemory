---
type: CommandRun
title: Test run reports 9 failures in test_projects_rpc.py
description: Post-tool-call terminal output from ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mxiyzpij_1101550d7c33
tags: ["test suite execution", "pytest failure analysis", "CI/CD test pipeline", "terminal command output parsing", "commandrun"]
timestamp: 2026-12-11T12:36:31.339467+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A terminal command executed the test suite for three test files in the hermes-agent project. The summary shows 52 passed and 9 failed, with all failures isolated to tests/tui_gateway/test_projects_rpc.py. Because output was piped through grep and head, the reported exit code 0 is unreliable and the run should be considered failed until re-run without the pipe.

## Facts
- Command: scripts/run_tests.sh tests/tui_gateway/test_projects_rpc.py tests/hermes_cli/test_projects_cli.py tests/hermes_cli/test_projects_db.py with 10 workers
- Result: 52 tests passed, 9 tests failed across 3 files
- All 9 failures are in tests/tui_gateway/test_projects_rpc.py (40 passed, 9 failed)
- Test execution took 17.6s; total duration_ms was 21747
- Exit code 0 is from the pipe (grep/head), not the test command; hint says treat as FAILED until re-run without piping

## Concepts
- test suite execution
- pytest failure analysis
- CI/CD test pipeline
- terminal command output parsing

## Files
- `~/.hermes/hermes-agent/scripts/run_tests.sh`
- `tests/tui_gateway/test_projects_rpc.py`
- `tests/hermes_cli/test_projects_cli.py`
- `tests/hermes_cli/test_projects_db.py`

_Importance: 5 · Confidence: 1_
