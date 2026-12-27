---
type: Error
title: pytest INTERNALERROR due to Python 3.9 union type syntax
description: Running tests/gateway/test_bang_shell.py in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mugblwtx_b70346da3602
tags: ["Python 3.9 vs 3.10 compatibility", "PEP 604 union type syntax (X \| Y)", "pytest_configure hook failure", "Python type hints", "error"]
timestamp: 2026-09-25T02:07:17.106797+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

pytest failed with INTERNALERROR during configuration because hermes_constants.py uses the X | Y | None union type annotation syntax, which is only supported in Python 3.10+. The environment runs Python 3.9, causing a TypeError at module import time. The reported exit_code 0 is misleading because it comes from head, not pytest.

## Facts
- Command: cd ~/.hermes/hermes-agent && python3 -m pytest tests/gateway/test_bang_shell.py -v 2&1 | head -80
- Python version is 3.9 (site-packages path confirms this)
- Error: TypeError: unsupported operand type(s) for |: 'type' and 'type' in hermes_constants.py line 29
- Offending code: def set_hermes_home_override(path: str | Path | None) -> Token:
- The \| union type syntax requires Python 3.10+ (PEP 604), not supported in Python 3.9
- Failure occurs during pytest_configure in tests/conftest.py via _relocate_basetemp_outside_operator_home importing hermes_constants
- exit_code 0 is from head command, not pytest; run should be treated as FAILED
- Recommendation: re-run without pipe to get real pytest exit code

## Concepts
- Python 3.9 vs 3.10 compatibility
- PEP 604 union type syntax (X \| Y)
- pytest_configure hook failure
- Python type hints

## Files
- `~/.hermes/hermes-agent/hermes_constants.py`
- `~/.hermes/hermes-agent/tests/conftest.py`
- `~/.hermes/hermes-agent/tests/gateway/test_bang_shell.py`

_Importance: 5 · Confidence: 1_
