---
type: CommandRun
title: Search and inspect session.profile.move implementation
description: Investigating the profile move logic and its corresponding tests
resource: agentmemory://observation/obs_mvum0fl0_c569408529dc
tags: ["session profile move", "authority connection", "session archiving", "gateway authority", "commandrun"]
timestamp: 2026-10-30T06:46:59.553996+00:00
source: agentmemory
session_id: 20261030_014458_fc51f2
importance: 5
confidence: 1
---
# Summary

The user searched for references to the `session.profile.move` operation across the gateway and TUI layers. The findings reveal the implementation details, the contract definition, and a unit test that validates the session transfer and archiving logic.

## Facts
- The command `session.profile.move` is implemented in `gateway/session_controls.py` via the `profile_move` method.
- The method is exposed in `tui_gateway/methods_session.py` under the `@method("session.profile.move")` decorator.
- The contract is defined in `tui_gateway/contracts/sessions.py` using `SessionProfileMoveParams` and `SessionProfileMoveResult`.
- Test `test_moves_the_row_and_archives_the_source` confirms that moving a session transfers it to the target profile and marks the source row with `end_reason="adopted_by_profile"` and `archived=1`.
- The move must be handled by the authority because the TUI gateway refuses to fall back to legacy handlers for `session.*` verbs.

## Concepts
- session profile move
- authority connection
- session archiving
- gateway authority

## Files
- `gateway/session_controls.py`
- `tui_gateway/methods_session.py`
- `tui_gateway/contracts/sessions.py`
- `tests/gateway/test_session_profile_move_authority.py`

_Importance: 5 · Confidence: 1_
