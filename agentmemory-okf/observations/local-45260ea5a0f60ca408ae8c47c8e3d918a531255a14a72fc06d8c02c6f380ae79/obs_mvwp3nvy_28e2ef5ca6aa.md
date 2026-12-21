---
type: CommandRun
title: move_to_project test fails on real Hermes home I/O
description: Targeted pytest run with temporary HERMES_HOME triggered home I/O guard
resource: agentmemory://observation/obs_mvwp3nvy_28e2ef5ca6aa
tags: ["pytest", "HERMES_HOME isolation", "home I/O guard", "session policy verbs", "move_to_project", "test harness bug", "commandrun"]
timestamp: 2026-10-31T17:49:01.480023+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 5
confidence: 1
---
# Summary

A targeted pytest run for the move_to_project session-policy verb failed because the home I/O guard detected file access against the real Hermes home through a git module path. The failure points to a test isolation/harness bug rather than a confirmed failure of the move_to_project behavior.

## Facts
- Ran ./.venv/bin/pytest tests/gateway/test_session_policy_verbs.py -k move_to_project -q from ~/.hermes/hermes-agent with HERMES_HOME set to a temporary /tmp/hermes-test-home-XXXX directory.
- Test test_move_to_project_rehomes_the_policy_and_row_and_refuses_mid_turn failed with an assertion at tests/home_io_guard.py:160.
- Assertion text: TEST BUG: file I/O against the REAL hermes home: /Users/davec/.hermes/hermes-agent/../.git/modules/hermes-agent/hermes-update-pull
- Guard guidance: use the isolated HERMES_HOME or a temporary fixture instead.
- Result was 1 failed and 1 deselected in 6.72s; the pipeline exit code 0 came from tail and is not the pytest result.
- The command was flagged as a recursive delete and auto-approved by smart approval.

## Concepts
- pytest
- HERMES_HOME isolation
- home I/O guard
- session policy verbs
- move_to_project
- test harness bug

## Files
- `tests/gateway/test_session_policy_verbs.py`
- `tests/home_io_guard.py`

_Importance: 5 · Confidence: 1_
