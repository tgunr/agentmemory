---
type: CommandRun
title: Test run reveals 9 failures in test_projects_rpc.py
description: Ran 3 test files via scripts/run_tests.sh in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mxiy9wvm_a2984624cf19
tags: ["pytest", "test failure", "remote scan cache", "TUI gateway", "integration testing", "commandrun"]
timestamp: 2026-12-11T12:16:27.826766+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 4
confidence: 1
---
# Summary

A test suite execution across three test files completed with 52 passing and 9 failing tests. All failures are concentrated in tests/tui_gateway/test_projects_rpc.py, involving remote scan cache behavior, session activity handling, tilde expansion, and discovery clearing. The reported exit code 0 is from the pipeline's final command (head/grep), not the test runner, so the run should be treated as failed until verified without piping.

## Facts
- 3 test files executed: tests/tui_gateway/test_projects_rpc.py, tests/hermes_cli/test_projects_cli.py, tests/hermes_cli/test_projects_db.py
- Results: 52 passed, 9 failed; 1 of 3 files failed
- All 9 failures are in tests/tui_gateway/test_projects_rpc.py
- Failing tests cover remote scan cache merge/replace behavior, tilde expansion, missing/unreadable root handling, newer policy overwrite, session activity, and disabled discovery cache clearing
- Pipeline exit code 0 is from grep/head, not pytest; run should be treated as failed until re-run without pipe
- Test duration: 17.9s with 10 workers; total command duration 22186ms

## Concepts
- pytest
- test failure
- remote scan cache
- TUI gateway
- integration testing

## Files
- `tests/tui_gateway/test_projects_rpc.py`
- `tests/hermes_cli/test_projects_cli.py`
- `tests/hermes_cli/test_projects_db.py`
- `scripts/run_tests.sh`

_Importance: 4 · Confidence: 1_
