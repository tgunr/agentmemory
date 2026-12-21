---
type: CommandRun
title: pytest session profile move tests fail with AttributeError
description: cd ~/.hermes/hermes-agent && scripts/run_tests.sh ... -q 2>&1 | tail -60
resource: agentmemory://observation/obs_mxhr9a1l_a85e5febf260
tags: ["pytest", "AttributeError", "Persistence assembly", "session.profile.move", "tui_gateway", "commandrun"]
timestamp: 2026-12-10T16:12:14.745542+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A pytest run targeting session profile move and projects tests completed with failures. Three tests in tests/tui_gateway/test_session_profile_move.py and two in tests/gateway/test_session_profile_move_authority.py failed due to AttributeError: get_session. The Persistence object's __getattr__ raises for names not in _FORWARDED, and get_session is not forwarded, breaking session.profile.move method calls in tui_gateway/methods_session.py line 1073.

## Facts
- Command ran tests/gateway/test_session_profile_move_authority.py, tests/tui_gateway/test_session_profile_move.py, tests/hermes_cli/test_projects_db.py, tests/tui_gateway/test_projects_rpc.py, tests/hermes_cli/test_projects_cli.py
- 3 tests failed in tests/tui_gateway/test_session_profile_move.py: test_moves_session_and_archives_the_source, test_refuses_a_second_move_of_the_same_id, test_unknown_session_and_missing_params
- 2 tests failed in tests/gateway/test_session_profile_move_authority.py
- Root cause: AttributeError: get_session raised by Persistence.__getattr__ in persistence_assembly.py:73 because get_session is not in _FORWARDED
- Call chain: tui_gateway/methods_session.py:1073 calls src_db.get_session(target), triggering __getattr__ on Persistence object
- Exit code 0 is from tail pipeline, not pytest; output contains failure indicators
- Duration: 29247ms, status: ok, task_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729

## Concepts
- pytest
- AttributeError
- Persistence assembly
- session.profile.move
- tui_gateway

## Files
- `tests/tui_gateway/test_session_profile_move.py`
- `tests/gateway/test_session_profile_move_authority.py`
- `tui_gateway/methods_session.py`
- `persistence_assembly.py`
- `scripts/run_tests.sh`

_Importance: 5 · Confidence: 1_
