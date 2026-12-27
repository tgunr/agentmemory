---
type: CommandRun
title: Test failure: FOREIGN KEY constraint in nested project round trips
description: Ran in ~/.hermes/hermes-agent against hermes_cli/projects_db.py and tests/tui_gateway/test_projects_rpc.py
resource: agentmemory://observation/obs_mxiyt2q7_52202f0c30b4
tags: ["FOREIGN KEY constraint violation", "RPC contract testing", "projects_db.py", "test_nested_project_round_trips_through_the_rpc_contract", "commandrun"]
timestamp: 2026-12-11T12:31:21.871771+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 6
confidence: 1
---
# Summary

A test for nested project round trips through the RPC contract failed because a FOREIGN KEY constraint was violated (error code 5061). The command ran in ~/.hermes/hermes-agent, first grepping for _resolve_parent in hermes_cli/projects_db.py, then executing the failing test. The pipeline exit code 0 was from the grep/head pipe, not pytest, so the run must be treated as FAILED until re-run without piping.

## Facts
- Test test_nested_project_round_trips_through_the_rpc_contract FAILED with AssertionError: FOREIGN KEY constraint failed (code 5061)
- Test file: tests/tui_gateway/test_projects_rpc.py; source file referenced: hermes_cli/projects_db.py
- Run summary: 1 failed, 48 deselected in 0.76s; pipeline exit code 0 was misleading (from pipe, not pytest)
- Error response: {'code': 5061, 'message': 'FOREIGN KEY constraint failed'} returned from RPC contract
- Command searched for _resolve_parent in hermes_cli/projects_db.py before running tests

## Concepts
- FOREIGN KEY constraint violation
- RPC contract testing
- projects_db.py
- test_nested_project_round_trips_through_the_rpc_contract

## Files
- `~/.hermes/hermes-agent/hermes_cli/projects_db.py`
- `~/.hermes/hermes-agent/tests/tui_gateway/test_projects_rpc.py`

_Importance: 6 · Confidence: 1_
