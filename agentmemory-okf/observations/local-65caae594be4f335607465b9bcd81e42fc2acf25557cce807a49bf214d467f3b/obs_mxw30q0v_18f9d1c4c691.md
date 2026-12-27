---
type: Error
title: unittest collection failed: missing 'support' module
description: Running tests/test_runner.py in t_8742a3cd base workspace
resource: agentmemory://observation/obs_mxw30q0v_18f9d1c4c691
tags: ["Python import error", "ModuleNotFoundError", "PYTHONPATH", "unittest collection failure", "error"]
timestamp: 2026-12-20T16:50:17.407048+00:00
source: agentmemory
session_id: local-65caae594be4f335607465b9bcd81e42fc2acf25557cce807a49bf214d467f3b
importance: 5
confidence: 1
---
# Summary

The test run did not execute any tests because test_runner.py could not be imported. The missing 'support' module suggests a PYTHONPATH or package-layout issue; the test imports 'support' as a top-level module but it is not installed or discoverable from the current working directory.

## Facts
- Command run: python3 -m unittest tests/test_runner.py -v
- Test module failed to import at tests/test_runner.py line 13: from support import serve
- Error: ModuleNotFoundError: No module named 'support'
- Exit code reported 0 came from tail pipe, not the test command; real result is failure
- unittest ran 1 test, 0 passed, collection error

## Concepts
- Python import error
- ModuleNotFoundError
- PYTHONPATH
- unittest collection failure

## Files
- `/home/davec/.hermes/kanban/workspaces/t_8742a3cd/base/tests/test_runner.py`

_Importance: 5 · Confidence: 1_
