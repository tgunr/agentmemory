---
type: CommandRun
title: Test run shows 2 failures in test_projects_rpc.py
description: pytest execution via scripts/run_tests.sh on three test files
resource: agentmemory://observation/obs_mwgxwoxs_fbee8218a35b
tags: ["pytest", "test failure", "Python testing", "commandrun"]
timestamp: 2026-11-14T21:50:56.316791+00:00
source: agentmemory
session_id: local-c79a1792a581ab52288ff7977f9a6791a4872a595f133ed8252418add438aa0e
importance: 5
confidence: 1
---
# Summary

A test suite execution across three test files completed with 27 passing and 2 failing tests. Both failures are in tests/tui_gateway/test_projects_rpc.py, involving an AssertionError about an extra item 'only' at line 778. The reported exit code 0 is misleading because it came from the tail command in the pipeline, not pytest itself.

## Facts
- Command ran: scripts/run_tests.sh tests/gateway/test_session_profile_move_authority.py tests/tui_gateway/test_session_profile_move.py tests/tui_gateway/test_projects_rpc.py -q
- Result: 2 failed, 27 passed in 3.62s
- Failures both in tests/tui_gateway/test_projects_rpc.py
- Failed test: test_record_repos_writes_to_the_requested_profiles_projects_db
- Failed test: test_projects_without_a_profile_stay_on_the_launch_home
- AssertionError at tests/tui_gateway/test_projects_rpc.py:778: 'Right contains one more item: '\''only'\'''
- Exit code 0 is from tail pipeline, not the test command; run without pipe to get real exit code

## Concepts
- pytest
- test failure
- Python testing

## Files
- `tests/tui_gateway/test_projects_rpc.py`

_Importance: 5 · Confidence: 1_
