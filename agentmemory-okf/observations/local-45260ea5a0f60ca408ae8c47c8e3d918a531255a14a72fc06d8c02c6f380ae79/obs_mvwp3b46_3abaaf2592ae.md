---
type: CommandRun
title: move_to_project test failed by real Hermes home I/O guard
description: Targeted pytest run for tests/gateway/test_session_policy_verbs.py -k move_to_project
resource: agentmemory://observation/obs_mvwp3b46_3abaaf2592ae
tags: ["pytest", "home IO guard", "HERMES_HOME isolation", "session policy verbs", "move_to_project", "commandrun"]
timestamp: 2026-10-31T17:48:44.930649+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 4
confidence: 1
---
# Summary

A targeted pytest run for the move_to_project session-policy verb failed because a test performed file I/O against the real Hermes home path instead of using the isolated HERMES_HOME or temporary fixture. The failure comes from the home IO guard, so the implementation should not be assumed broken until re-tested. The pipeline exit code was misleading and the test needs a clean unpiped rerun.

## Facts
- Ran pytest from ~/.hermes/hermes-agent with HERMES_HOME=/Users/davec/.hermes using ./.venv/bin/pytest tests/gateway/test_session_policy_verbs.py -k move_to_project -q.
- Result: test_move_to_project_rehomes_the_policy_and_row_and_refuses_mid_turn failed; 1 failed, 1 deselected in 1.11s.
- Failure is AssertionError at tests/home_io_guard.py:160: TEST BUG: file I/O against the REAL hermes home: /Users/davec/.hermes/hermes-agent/../.git/modules/hermes-agent/hermes-update-pull.
- Guard message says to use the isolated HERMES_HOME or a temporary fixture instead of real home file I/O.
- Reported exit_code 0 is from the tail pipeline, not pytest; the run should be treated as failed and re-run without piping.

## Concepts
- pytest
- home IO guard
- HERMES_HOME isolation
- session policy verbs
- move_to_project

## Files
- `tests/gateway/test_session_policy_verbs.py`
- `tests/home_io_guard.py`

_Importance: 4 · Confidence: 1_
