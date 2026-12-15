---
type: CommandRun
title: pytest execution failed
description: Running session profile move tests via pyenv
resource: agentmemory://observation/obs_mvuh94pb_7c79dc7ba5b4
tags: ["pytest", "pyenv", "Python environment configuration", "unit testing", "commandrun"]
timestamp: 2026-10-30T04:33:47.276507+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 4
confidence: 1
---
# Summary

The attempt to run specific TUI gateway tests failed because pytest is not installed in the current pyenv Python 3.13.2 environment. This prevents the verification of session profile move functionality.

## Facts
- Command: PYENV_VERSION=3.13.2 pyenv exec python3 -m pytest tests/tui_gateway/test_session_profile_move.py
- Error: No module named pytest
- Environment: Python 3.13.2 managed by pyenv

## Concepts
- pytest
- pyenv
- Python environment configuration
- unit testing

## Files
- `tests/tui_gateway/test_session_profile_move.py`

_Importance: 4 · Confidence: 1_
