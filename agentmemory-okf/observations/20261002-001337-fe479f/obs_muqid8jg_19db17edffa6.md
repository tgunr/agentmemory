---
type: CommandRun
title: Python test suite passes 108 tests; npm test not configured
description: Ran pytest and npm test in imgtagplus-fork project
resource: agentmemory://observation/obs_muqid8jg_19db17edffa6
tags: ["pytest", "FastAPI TestClient", "Starlette deprecation warning", "npm test script", "httpx2 migration", "commandrun"]
timestamp: 2026-10-02T05:14:11.449350+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

Ran the project's Python test suite via pytest in the .venv environment; all 108 tests passed with only a deprecation warning about starlette TestClient/httpx. The npm test script is not defined in package.json, so `npm run test` exited with an error. This confirms Python tests are green while the Node.js side lacks a configured test command.

## Facts
- pytest executed 108 tests, all passed in 2.43s with -o addopts="" -q
- StarletteDeprecationWarning: httpx with starlette.testclient is deprecated; install httpx2 instead (from fastapi/testclient.py)
- npm run test failed: "Error: no test specified" because package.json has no test script
- Overall command exit code was 0
- Project located at /Users/davec/Desktop/DXF/imgtagplus-fork, Python venv at .venv with Python 3.13

## Concepts
- pytest
- FastAPI TestClient
- Starlette deprecation warning
- npm test script
- httpx2 migration

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork`
- `.venv/lib/python3.13/site-packages/fastapi/testclient.py`

_Importance: 5 · Confidence: 1_
