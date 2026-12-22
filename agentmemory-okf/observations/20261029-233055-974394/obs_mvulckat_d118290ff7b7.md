---
type: CommandRun
title: pytest test run fails due to missing pytest module
description: Command executed in hermes-agent directory
resource: agentmemory://observation/obs_mvulckat_d118290ff7b7
tags: ["pytest", "Python virtual environment", "missing module", "test execution", "commandrun"]
timestamp: 2026-10-30T06:28:25.922131+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to execute pytest tests for session profile move functionality in the hermes-agent project, but failed because the pytest module was not installed in the target Python virtual environment. The hermes version check prefix was silenced, and pytest output was piped through tail to show only the last five lines.

## Facts
- Attempted to run pytest on tests/tui_gateway/test_session_profile_move.py with -q flag, output piped through tail -5
- Target Python interpreter: /Users/davec/.hermes/installs/977a2b64e85cdb79/environments/a4244baecfb147fd985df7525acc4d79/venv/bin/python
- Error message: No module named pytest
- Exit code was 0; working directory: /Users/davec/.hermes/hermes-agent
- Command chain included silenced hermes --version check before pytest invocation

## Concepts
- pytest
- Python virtual environment
- missing module
- test execution

## Files
- `tests/tui_gateway/test_session_profile_move.py`

_Importance: 3 · Confidence: 1_
