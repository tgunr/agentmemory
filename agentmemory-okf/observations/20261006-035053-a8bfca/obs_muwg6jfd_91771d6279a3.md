---
type: CommandRun
title: pytest run on imgtagplus: 2 tests failed
description: Ran .venv/bin/python -m pytest tests/ in /Users/davec/Desktop/DXF/imgtagplus
resource: agentmemory://observation/obs_muwg6jfd_91771d6279a3
tags: ["pytest", "pytest-asyncio", "async testing", "Starlette test client deprecation", "commandrun"]
timestamp: 2026-10-06T08:59:36.790411+00:00
source: agentmemory
session_id: 20261006_035053_a8bfca
importance: 5
confidence: 1
---
# Summary

Executed the imgtagplus test suite with pytest. Most tests passed (127), but two browse-directory tests in test_server_browse.py failed because pytest-asyncio is not installed, so @pytest.mark.asyncio is unrecognized. A Starlette deprecation warning about httpx/testclient was also emitted. The reported exit code 0 belongs to tail, not pytest, so the run should be considered failed until re-run without piping.

## Facts
- 127 tests passed, 2 tests failed, 3 warnings in 1.06s
- Failed tests: test_browse_directory_lists_child_directories and test_browse_directory_defaults_to_home in tests/test_server_browse.py
- Failures caused by missing async test plugin; pytest-asyncio not installed, @pytest.mark.asyncio mark is unknown
- StarletteDeprecationWarning: httpx with starlette.testclient is deprecated, install httpx2 instead
- Virtual environment uses Python 3.14 at .venv/lib/python3.14/site-packages
- Exit code 0 is from tail, not pytest; run must be treated as FAILED until re-run without pipe

## Concepts
- pytest
- pytest-asyncio
- async testing
- Starlette test client deprecation

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/tests/test_server_browse.py`
- `/Users/davec/Desktop/DXF/imgtagplus/.venv/lib/python3.14/site-packages/fastapi/testclient.py`

_Importance: 5 · Confidence: 1_
