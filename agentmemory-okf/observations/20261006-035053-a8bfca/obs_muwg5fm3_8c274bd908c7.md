---
type: CommandRun
title: Run pytest tests in imgtagplus venv
description: pytest module not installed in venv
resource: agentmemory://observation/obs_muwg5fm3_8c274bd908c7
tags: ["pytest", "virtualenv", "test runner", "commandrun"]
timestamp: 2026-10-06T08:58:45.193880+00:00
source: agentmemory
session_id: 20261006_035053_a8bfca
importance: 3
confidence: 1
---
# Summary

Attempted to run tests/test_metadata.py and tests/test_app_runtime.py via pytest in the project virtual environment, but pytest is not installed in .venv. Tests could not execute; pytest (or equivalent test runner) needs to be installed or invoked differently.

## Facts
- Command attempted: .venv/bin/python -m pytest tests/test_metadata.py tests/test_app_runtime.py -q
- Output: /Users/davec/Desktop/DXF/imgtagplus/.venv/bin/python: No module named pytest
- Working directory: /Users/davec/Desktop/DXF/imgtagplus

## Concepts
- pytest
- virtualenv
- test runner

## Files
- `tests/test_metadata.py`
- `tests/test_app_runtime.py`

_Importance: 3 · Confidence: 1_
