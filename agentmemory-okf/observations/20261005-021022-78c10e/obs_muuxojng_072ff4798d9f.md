---
type: CommandRun
title: pytest failures in server browse sandbox tests
description: Ran pytest via uv in /Users/davec/Desktop/DXF/imgtagplus; two tests failed
resource: agentmemory://observation/obs_muuxojng_072ff4798d9f
tags: ["pytest", "FastAPI TestClient", "sandbox path validation", "asyncio pytest marker", "Starlette httpx deprecation", "commandrun"]
timestamp: 2026-10-05T07:33:58.009720+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 6
confidence: 1
---
# Summary

A pytest run of the project's server browse tests failed for two sandbox-related directory tests. The output also showed an unregistered asyncio marker warning and a Starlette TestClient/httpx deprecation warning. Because the command was piped to tail, the reported exit code 0 is unreliable and the command should be rerun without the pipe.

## Facts
- Ran pytest through uv with pytest and httpx in /Users/davec/Desktop/DXF/imgtagplus.
- Failing tests: tests/test_server_browse.py::test_browse_directory_rejects_path_outside_sandbox and tests/test_server_browse.py::test_browse_directory_lists_child_directories_in_sandbox.
- pytest emitted Unknown pytest.mark.asyncio warning at tests/test_server_browse.py:31 because the asyncio marker was not registered.
- StarletteDeprecationWarning said httpx with starlette.testclient is deprecated and recommended httpx2; the warning referenced fastapi/testclient.py:1.
- The observed exit code 0 came from the tail pipeline, not pytest, so the true pytest result is not established by this output.

## Concepts
- pytest
- FastAPI TestClient
- sandbox path validation
- asyncio pytest marker
- Starlette httpx deprecation

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/tests/test_server_browse.py`

_Importance: 6 · Confidence: 1_
