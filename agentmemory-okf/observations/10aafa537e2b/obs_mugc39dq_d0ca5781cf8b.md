---
type: Error
title: hermes_constants import fails on Python version lacking PEP 604 union syntax
description: named_profile_home uses str | Path annotation unsupported by current interpreter
resource: agentmemory://observation/obs_mugc39dq_d0ca5781cf8b
tags: ["PEP 604 union types", "Python version compatibility", "type annotation error", "error"]
timestamp: 2026-09-25T02:20:46.524132+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 6
confidence: 1
---
# Summary

The hermes_constants module cannot be imported because named_profile_home's type annotation uses the newer `str | Path` union syntax, which the installed Python interpreter does not support. This blocks any code path that imports hermes_constants, likely due to a Python version mismatch (below 3.10).

## Facts
- Command run from ~/.hermes/hermes-agent: python3 -c "import hermes_constants; print('import ok')"
- Failure at /Users/davec/.hermes/hermes-agent/hermes_constants.py line 266 in function named_profile_home
- Signature uses str | Path annotation, which requires Python 3.10+ (PEP 604)
- Current python3 raises TypeError: unsupported operand type(s) for |: 'type' and 'type'
- Exit code reported as 0 despite traceback in output

## Concepts
- PEP 604 union types
- Python version compatibility
- type annotation error

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_constants.py`

_Importance: 6 · Confidence: 1_
