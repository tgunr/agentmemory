---
type: CommandRun
title: Pytest failure in test_cookie_header due to fixture unpacking error
description: Terminal test run in amazon-access workspace
resource: agentmemory://observation/obs_mxuea056_bae49bb6d6d5
tags: ["pytest", "test fixture", "TypeError", "test failure", "Python testing", "commandrun"]
timestamp: 2026-12-19T12:29:53.850601+00:00
source: agentmemory
session_id: local-b9b17ad804bc7de3cea1c296259f6374a67493d1823e2497d51f28c924347c60
importance: 5
confidence: 1
---
# Summary

A pytest suite in the amazon-access workspace ran 34 tests with 33 passing and 1 failure. The failing test, test_cookie_header, raises a TypeError because it attempts to unpack a pytest FixtureFunctionDefinition object instead of an iterable fixture value at line 174 of tests/test_session.py. Because the command output was piped through tail, the exit code 0 is misleading and the run must be re-run without piping to determine the true pytest exit status.

## Facts
- Command executed: cd /home/davec/.hermes/kanban/workspaces/t_9f86a4a2/amazon-access && /tmp/amz-venv/bin/python -m pytest 2>&1 | tail -40
- Results: 33 passed, 1 failed in 0.12s
- Failed test: tests/test_session.py::test_cookie_header
- Error: TypeError: cannot unpack non-iterable FixtureFunctionDefinition object at tests/test_session.py:174
- Code attempting unpack: store, _, _ = env
- Reported exit code 0 is from tail pipeline, not pytest; true exit code unknown
- Hint: re-run without pipe to get accurate exit code

## Concepts
- pytest
- test fixture
- TypeError
- test failure
- Python testing

## Files
- `/home/davec/.hermes/kanban/workspaces/t_9f86a4a2/amazon-access/tests/test_session.py`
- `/tmp/amz-venv/bin/python`

_Importance: 5 · Confidence: 1_
