---
type: CommandRun
title: Test failure: nested project round trips RPC contract
description: pytest run for tests/tui_gateway/test_projects_rpc.py
resource: agentmemory://observation/obs_mxiy8hve_545e4d05cd11
tags: ["foreign key constraint", "pytest", "RPC contract testing", "SQLite database integrity", "commandrun"]
timestamp: 2026-12-11T12:15:21.722307+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A single selected test in the TUI gateway RPC test suite failed with a foreign key constraint violation (error code 5061) during nested project round trips through the RPC contract. The _rpc helper at line 1081 asserted no error in the response, but received {'code': 5061, 'message': 'FOREIGN KEY constraint failed'} instead, indicating a database integrity issue in the test scenario or RPC implementation.

## Facts
- Command: cd ~/.hermes/hermes-agent && scripts/run_tests.sh tests/tui_gateway/test_projects_rpc.py -k nested_project_round_trips --tb=short 2>&1 | tail -60
- Failed test: test_nested_project_round_trips_through_the_rpc_contract at tests/tui_gateway/test_projects_rpc.py:1087
- Error: FOREIGN KEY constraint failed, code 5061, returned by _rpc helper at line 1081
- Results: 1 selected, 1 failed, 48 deselected; duration 3.0s test time, 6837ms total
- Environment: darwin, Python 3.14.9, pytest 9.1.1, rootdir /Users/davec/.hermes/hermes-agent

## Concepts
- foreign key constraint
- pytest
- RPC contract testing
- SQLite database integrity

## Files
- `tests/tui_gateway/test_projects_rpc.py`
- `~/.hermes/hermes-agent`

_Importance: 5 · Confidence: 1_
