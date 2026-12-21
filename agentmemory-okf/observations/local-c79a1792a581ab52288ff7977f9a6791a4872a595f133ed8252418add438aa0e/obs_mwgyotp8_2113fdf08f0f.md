---
type: CommandRun
title: Test suite execution passes all 48 tests
description: Ran 6 hermes CLI/TUI/gateway test files via scripts/run_tests.sh
resource: agentmemory://observation/obs_mwgyotp8_2113fdf08f0f
tags: ["pytest", "test automation", "hermes CLI", "CI test execution", "commandrun"]
timestamp: 2026-11-14T22:12:48.856808+00:00
source: agentmemory
session_id: local-c79a1792a581ab52288ff7977f9a6791a4872a595f133ed8252418add438aa0e
importance: 5
confidence: 1
---
# Summary

A pytest test suite was run across six hermes agent test files covering CLI launcher behavior, session profile moves, TUI gateway projects RPC, and gateway session authority. All 48 tests passed with zero failures and five skips, completing in 13.0 seconds across 10 workers, confirming the tested features are functioning correctly.

## Facts
- Command executed in /Users/davec/.hermes/hermes-agent
- 6 test files executed: test_launcher_runtime_selection.py, test_relaunch.py, test_launcher.py, test_projects_rpc.py, test_session_profile_move_authority.py, test_session_profile_move.py
- Results: 48 tests passed, 0 failed, 5 skipped, 100% complete
- Execution time: 13.0s using 10 workers
- Exit code: 0, no errors

## Concepts
- pytest
- test automation
- hermes CLI
- CI test execution

## Files
- `tests/hermes_cli/test_launcher_runtime_selection.py`
- `tests/hermes_cli/test_relaunch.py`
- `tests/hermes_cli/test_launcher.py`
- `tests/tui_gateway/test_projects_rpc.py`
- `tests/gateway/test_session_profile_move_authority.py`
- `tests/tui_gateway/test_session_profile_move.py`
- `scripts/run_tests.sh`

_Importance: 5 · Confidence: 1_
