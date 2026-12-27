---
type: CommandRun
title: pytest suite run via uv completes with httpx deprecation warning
description: Workdir: /Users/davec/Desktop/DXF/imgtagplus
resource: agentmemory://observation/obs_muvd55pz_b3711f6fb1e6
tags: ["pytest", "FastAPI TestClient", "httpx deprecation", "uv package runner", "commandrun"]
timestamp: 2026-10-05T14:46:47.348677+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 4
confidence: 1
---
# Summary

Ran the Python test suite with uv in the imgtagplus project. The command exited successfully (code 0), but visible output was limited to the last four lines, showing a StarletteDeprecationWarning that httpx is deprecated with starlette.testclient and httpx2 should be installed instead. No test failures were visible in the truncated output.

## Facts
- Executed: uv run --with pytest --with httpx --with pytest-asyncio pytest -p no:cacheprovider -q 2>&1 | tail -4
- Exit code: 0, error: null
- Output truncated to tail -4; only StarletteDeprecationWarning visible
- Warning: Using httpx with starlette.testclient is deprecated; install httpx2 instead

## Concepts
- pytest
- FastAPI TestClient
- httpx deprecation
- uv package runner

## Files
- `/Users/davec/Desktop/DXF/imgtagplus`

_Importance: 4 · Confidence: 1_
