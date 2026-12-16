---
type: CommandRun
title: Pytest failure due to TypeError in hermes_constants.py
description: Running quick command args tests
resource: agentmemory://observation/obs_muf7lx0l_01853ad66b13
tags: ["Python type hinting", "PEP 604 union types", "Python version compatibility", "TypeError", "commandrun"]
timestamp: 2026-09-24T07:27:32.705119+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 6
confidence: 1
---
# Summary

The pytest execution failed because the code uses the pipe (|) operator for type unions in a way that is incompatible with the current Python version. This suggests the environment is running a Python version older than 3.10, where PEP 604 syntax is not supported.

## Facts
- Command: python3 -m pytest tests/hermes_cli/test_quick_command_args.py
- Error: TypeError: unsupported operand type(s) for |: 'type' and 'type'
- Location: hermes_constants.py, line 20, in _HERMES_HOME_OVERRIDE definition
- The error occurs during type hinting: ContextVar[str | object]

## Concepts
- Python type hinting
- PEP 604 union types
- Python version compatibility
- TypeError

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_constants.py`
- `/Users/davec/.hermes/hermes-agent/tests/conftest.py`

_Importance: 6 · Confidence: 1_
