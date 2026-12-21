---
type: CommandRun
title: Pytest suite: 2 failed, 57 passed
description: Server tests failing on foreign-origin rejection and rate limiting
resource: agentmemory://observation/obs_muoktafa_53b1736bc697
tags: ["pytest", "rate limiting / HTTP 429", "CORS origin validation", "FastAPI TestClient", "Starlette deprecation warning", "worker failure handling", "commandrun"]
timestamp: 2026-09-30T20:47:07.262519+00:00
source: agentmemory
session_id: 20260930_153626_3a0474
importance: 5
confidence: 1
---
# Summary

The test suite was executed with output piped through tail, reporting 57 passing and 2 failing tests. One failure involves a non-JSON response body in the foreign origin rejection test, and the other shows an unexpected HTTP 429 (rate limited) instead of 200 during the tagging worker failure test. The 429 suggests rate limiting logic is leaking into test scenarios, and the pipe hides the true non-zero pytest exit status.

## Facts
- Command run in /Users/davec/Desktop/DXF/imgtagplus using /tmp/imgtagplus-venv/bin/python
- Result: 2 failed, 57 passed, 1 warning in 11.28s
- FAILED tests/test_server_origin.py::test_origin_foreign_rejected - json.decoder.JSONDecodeError: Expecting value: line 1 column 1 (char 0)
- FAILED tests/test_server_tagging.py::test_done_event_reports_failed_when_worker_returns_nonzero - assert 429 == 200
- Warning: StarletteDeprecationWarning - using httpx with starlette.testclient is deprecated; install httpx2 instead
- Piping through tail masked the real pytest exit code; a 429 response suggests rate limiting interfering with tests

## Concepts
- pytest
- rate limiting / HTTP 429
- CORS origin validation
- FastAPI TestClient
- Starlette deprecation warning
- worker failure handling

## Files
- `tests/test_server_origin.py`
- `tests/test_server_tagging.py`

_Importance: 5 · Confidence: 1_
