---
type: CommandRun
title: Ran TUI gateway test suite via run_tests.sh
description: Executed scripts/run_tests.sh on contracts and two specific test files in hermes-agent
resource: agentmemory://observation/obs_muokrrw7_b705bfcb7631
tags: ["test execution", "shell script runner", "pytest timing", "commandrun"]
timestamp: 2026-09-30T20:45:56.597146+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

Ran a subset of TUI gateway tests using the project's run_tests.sh script. All tests passed successfully with exit code 0. The output shows timing information for the slowest tests, indicating the test suite completed within the 570-second timeout.

## Facts
- Working directory: /Users/davec/.hermes/hermes-agent
- Command: scripts/run_tests.sh tests/tui_gateway/contracts/ tests/tui_gateway/test_submit_row_session_target.py tests/tui_gateway/test_lazy_session_regressions.py
- Exit code: 0 (all tests passed)
- Execution duration: 6.62 seconds
- Top slowest tests: test_submit_row_session_target.py (2.94s), test_lazy_session_regressions.py (2.81s), test_generated.py (1.58s), test_profile_rename_history.py (0.99s)

## Concepts
- test execution
- shell script runner
- pytest timing

## Files
- `/Users/davec/.hermes/hermes-agent/scripts/run_tests.sh`
- `tests/tui_gateway/contracts/`
- `tests/tui_gateway/test_submit_row_session_target.py`
- `tests/tui_gateway/test_lazy_session_regressions.py`

_Importance: 4 · Confidence: 1_
