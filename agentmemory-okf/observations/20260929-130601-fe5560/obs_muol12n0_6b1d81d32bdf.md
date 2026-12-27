---
type: CommandRun
title: Test suite executed with 21 failures across 3 test files
description: Ran pytest-style tests for tui_gateway and hermes_cli via run_tests.sh
resource: agentmemory://observation/obs_muol12n0_6b1d81d32bdf
tags: ["test execution", "pytest", "CI/CD", "test failure analysis", "commandrun"]
timestamp: 2026-09-30T20:53:10.425665+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Executed a shell-based test runner against three test files in the Hermes agent repository. The run completed with 33 passing and 21 failing tests, with failures concentrated in bang shell mode and readiness singleflight tests. Environment and dependency checks passed before test execution.

## Facts
- Working directory: /Users/davec/.hermes/hermes-agent
- Command: scripts/run_tests.sh tests/tui_gateway/test_readiness_singleflight.py tests/tui_gateway/test_queued_prompt_restart_retire.py tests/hermes_cli/test_bang_shell_mode.py
- Results: test_readiness_singleflight.py had 5 failures; test_queued_prompt_restart_retire.py had 2 passed, 1 failure; test_bang_shell_mode.py had 31 passed, 15 failures
- Summary: 3 files, 33 tests passed, 21 failed, 3 skipped, completed in 4.3s with 10 workers
- Prerequisites verified: Tools + dependencies installed, hash-verified via pm + uv.lock
- Exit code 0, execution duration 7.72s

## Concepts
- test execution
- pytest
- CI/CD
- test failure analysis

## Files
- `/Users/davec/.hermes/hermes-agent`
- `tests/tui_gateway/test_readiness_singleflight.py`
- `tests/tui_gateway/test_queued_prompt_restart_retire.py`
- `tests/hermes_cli/test_bang_shell_mode.py`
- `scripts/run_tests.sh`

_Importance: 5 · Confidence: 1_
