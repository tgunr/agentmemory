---
type: CommandRun
title: Execute gateway and TUI session profile tests
description: Running specific test scripts via bash
resource: agentmemory://observation/obs_mwwb8o19_fea36dc9018a
tags: ["integration testing", "session profile management", "gateway testing", "commandrun"]
timestamp: 2026-11-25T16:00:42.669Z
source: agentmemory
session_id: ses_dee01c6c6ffeNHhKai1yCGsfw7
importance: 4
confidence: 0.9
---
# Summary

The agent is executing a shell script to run specific test cases related to session profile movement in both the gateway and the TUI gateway components. This is likely to verify recent changes or ensure stability in authority move logic.

## Facts
- Command: scripts/run_tests.sh tests/gateway/test_session_profile_move_authority.py tests/tui_gateway/test_session_profile_move.py

## Concepts
- integration testing
- session profile management
- gateway testing

## Files
- `scripts/run_tests.sh`
- `tests/gateway/test_session_profile_move_authority.py`
- `tests/tui_gateway/test_session_profile_move.py`

_Importance: 4 · Confidence: 0.9_
