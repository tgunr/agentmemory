---
type: CommandRun
title: Read session policy verbs test for cwd rehoming
description: sed lines 75-125 of tests/gateway/test_session_policy_verbs.py
resource: agentmemory://observation/obs_mvwp2xkw_ebcfa4e1f6bb
tags: ["session policy verbs", "cwd rehoming / workspace mutation", "session_busy error handling", "pytest asyncio gateway tests", "commandrun"]
timestamp: 2026-10-31T17:48:27.388812+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 4
confidence: 1
---
# Summary

The agent inspected lines 75-125 of the gateway session policy verbs test to understand cwd rehoming behavior. The test confirms that workspace moves are blocked mid-turn with session_busy, applied after a turn reaches terminal status across the session row, local policy receipt, terminal JSON, and session.info, and rejected with invalid_params for missing targets.

## Facts
- Test function test_move_to_project_rehomes_the_policy_and_row_and_refuses_mid_turn validates cwd mutation semantics
- Mid-turn workspace mv while a turn is busy returns error reason session_busy and leaves cwd unchanged at project-a
- After a turn settles to terminal, mv updates session row cwd, local_receipt policy cwd, terminal_json TERMINAL_CWD, and session.info response to project-b
- Observed cwd history across turns equals [project-a, project-b]
- Moving to a nonexistent directory returns error reason invalid_params
- Test uses pytest.mark.asyncio, authority.submit, owner.dispatch, and rt.get_session_admission to wait for terminal status

## Concepts
- session policy verbs
- cwd rehoming / workspace mutation
- session_busy error handling
- pytest asyncio gateway tests

## Files
- `tests/gateway/test_session_policy_verbs.py`

_Importance: 4 · Confidence: 1_
