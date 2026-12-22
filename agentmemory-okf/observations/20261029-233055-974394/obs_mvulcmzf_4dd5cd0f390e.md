---
type: CommandRun
title: pytest module missing in Hermes agent virtual environment
description: Attempted to run session profile move tests via terminal
resource: agentmemory://observation/obs_mvulcmzf_4dd5cd0f390e
tags: ["pytest", "virtual environment", "Python module not found", "test execution failure", "commandrun"]
timestamp: 2026-10-30T06:28:29.397747+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 4
confidence: 1
---
# Summary

Attempted to run pytest tests for session profile move functionality in the Hermes agent project, but the virtual environment's Python interpreter lacks the pytest module, causing the test command to fail despite an exit code of 0.

## Facts
- Command executed: cd ~/.hermes/hermes-agent && (./venv/bin/python -m pytest tests/tui_gateway/test_session_profile_move.py -q 2>&1 | tail -8)
- Error message: /Users/davec/.hermes/hermes-agent/venv/bin/python: No module named pytest
- Exit code reported: 0
- Target test file: tests/tui_gateway/test_session_profile_move.py
- Python interpreter path: /Users/davec/.hermes/hermes-agent/venv/bin/python

## Concepts
- pytest
- virtual environment
- Python module not found
- test execution failure

## Files
- `/Users/davec/.hermes/hermes-agent/venv/bin/python`
- `tests/tui_gateway/test_session_profile_move.py`

_Importance: 4 · Confidence: 1_
