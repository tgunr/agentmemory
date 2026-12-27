---
type: CommandRun
title: pytest bang shell mode tests fail on Python 3.9 due to dataclasses.KW_ONLY import
description: Ran pytest tests/hermes_cli/test_bang_shell_mode.py in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mugdamoq_6150c6503227
tags: ["Python 3.9 dataclasses KW_ONLY compatibility", "pytest fixture ImportError", "Python version incompatibility", "commandrun"]
timestamp: 2026-09-25T02:54:29.973347+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

Running the bang shell mode test suite failed because agent/moa_loop.py imports KW_ONLY from dataclasses, which is unavailable in Python 3.9. The import is pulled in by the _moa_caches_isolated conftest fixture, so every test errored at setup before running. This is a Python version compatibility issue blocking the test suite.

## Facts
- Command: cd ~/.hermes/hermes-agent && python3 -m pytest tests/hermes_cli/test_bang_shell_mode.py -v 2>&1 | tail -120
- Error: ImportError: cannot import name 'KW_ONLY' from 'dataclasses' at agent/moa_loop.py:19
- Python 3.9 in use (/Library/Python/3.9 and Xcode Python3.framework); dataclasses.KW_ONLY requires Python 3.10+
- Import triggered by tests/conftest.py:2071 in _moa_caches_isolated fixture importing agent.moa_loop
- All tests in test_bang_shell_mode.py errored during fixture setup; none executed

## Concepts
- Python 3.9 dataclasses KW_ONLY compatibility
- pytest fixture ImportError
- Python version incompatibility

## Files
- `~/.hermes/hermes-agent/agent/moa_loop.py`
- `~/.hermes/hermes-agent/tests/conftest.py`
- `~/.hermes/hermes-agent/tests/hermes_cli/test_bang_shell_mode.py`

_Importance: 5 · Confidence: 1_
