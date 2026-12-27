---
type: CommandRun
title: Debug pytest vs direct python ruamel import difference
description: Investigating why ruamel is importable under pytest but not direct python
resource: agentmemory://observation/obs_muokpmre_58fd3d47d94d
tags: ["pytest conftest", "Python import path manipulation", "pydantic_core module", "ruamel.yaml", "virtual environment", "commandrun"]
timestamp: 2026-09-30T20:44:16.632067+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

Ran pytest collection on test_bang_gateway.py which failed due to missing pydantic_core._pydantic_core, then created a debug test confirming ruamel imports fine using the same venv python. This indicates conftest.py likely manipulates sys.path to make ruamel available during pytest runs, while direct python execution lacks that path manipulation.

## Facts
- Project root: /Users/davec/.hermes/hermes-agent
- Pytest collection of test_bang_busy_refusal fails: ModuleNotFoundError on pydantic_core._pydantic_core, no tests collected
- Debug test using same .venv/bin/python shows ruamel imports OK, 1 passed
- Debug test executable: /Users/davec/.hermes/hermes-agent/.venv/bin/python
- Created temporary debug test at tests/tui_gateway/_dbg_test.py to print sys.executable and test ruamel import
- Hypothesis: conftest.py modifies import path so ruamel is available under pytest

## Concepts
- pytest conftest
- Python import path manipulation
- pydantic_core module
- ruamel.yaml
- virtual environment

## Files
- `/Users/davec/.hermes/hermes-agent/tests/tui_gateway/test_bang_gateway.py`
- `/Users/davec/.hermes/hermes-agent/tests/tui_gateway/_dbg_test.py`

_Importance: 4 · Confidence: 1_
