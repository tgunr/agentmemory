---
type: Error
title: Python 3.10+ union type syntax fails on older Python
description: Import of hermes_constants fails due to str | object annotation
resource: agentmemory://observation/obs_mugcr7wc_a4c339e7bbf9
tags: ["Python version compatibility", "Python type hints / union type syntax", "error"]
timestamp: 2026-09-25T02:39:24.346335+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

Attempting to import hermes_constants failed because the file uses Python 3.10+ union type syntax (str | object) in a ContextVar annotation. The running Python interpreter does not support this syntax, raising TypeError. This indicates a Python version mismatch between the codebase and the runtime environment.

## Facts
- Command: cd ~/.hermes/hermes-agent && python3 -c "import hermes_constants; print('import ok')"
- Error: TypeError: unsupported operand type(s) for |: 'type' and 'type' at hermes_constants.py line 18
- Line 18: _HERMES_HOME_OVERRIDE: ContextVar[str | object] = ContextVar('_HERMES_HOME_OVERRIDE', default=_UNSET)
- Cause: X | Y type union syntax requires Python 3.10+, but running Python is older
- Exit code was 0 despite the traceback

## Concepts
- Python version compatibility
- Python type hints / union type syntax

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_constants.py`

_Importance: 5 · Confidence: 1_
