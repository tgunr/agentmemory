---
type: CommandRun
title: pytest run shows failure in test_run_no_vector_skips_svg
description: Executed full pytest suite in imgtagplus-fork repo; one test failed with AttributeError (truncated in output)
resource: agentmemory://observation/obs_mupxfvga_b3dbe3388000
tags: ["pytest", "test failure traceback", "AttributeError", "FastAPI TestClient", "Starlette deprecation warning", "Python 3.13 venv", "commandrun"]
timestamp: 2026-10-01T19:28:22.517347+00:00
source: agentmemory
session_id: 20261001_141756_f51cea
importance: 4
confidence: 1
---
# Summary

Running the project's test suite produced a failure in tests/test_app_runtime.py::test_run_no_vector_skips_svg raising an AttributeError, though the output was truncated by the tail pipe. Because the exit code came from the pipeline rather than pytest, the real failure status is unconfirmed; re-running pytest without a pipe is needed to see the full traceback and confirm the failure.

## Facts
- Command run: cd /Users/davec/Desktop/DXF/imgtagplus-fork && .venv/bin/python -m pytest -q 2>&1 | tail -6
- Test result: FAILED tests/test_app_runtime.py::test_run_no_vector_skips_svg with AttributeError (message truncated)
- Environment uses Python 3.13 with a virtualenv at .venv; FastAPI/Starlette TestClient emits a deprecation warning recommending httpx2 instead of httpx
- Reported exit_code 0 is from the tail pipeline, not pytest — actual test run must be re-run without pipe to get true exit code and full traceback

## Concepts
- pytest
- test failure traceback
- AttributeError
- FastAPI TestClient
- Starlette deprecation warning
- Python 3.13 venv

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_app_runtime.py`

_Importance: 4 · Confidence: 1_
