---
type: FileRead
title: Read test conftest and server tagging test file
description: Project: /Users/davec/Desktop/DXF/imgtagplus-fork
resource: agentmemory://observation/obs_mupz1lt6_04796fdfc589
tags: ["pytest fixtures", "FastAPI TestClient", "monkeypatching", "security headers", "Content Security Policy (CSP)", "fileread"]
timestamp: 2026-10-01T20:13:16.071513+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 4
confidence: 1
---
# Summary

The agent read tests/conftest.py and tests/test_server_tagging.py from the imgtagplus-fork project to understand test infrastructure and coverage. The tests use pytest fixtures, FastAPI TestClient, and monkeypatching to isolate the server tagging endpoint, covering validation, parameter clamping, accelerator passthrough, and security headers.

## Facts
- tests/conftest.py defines a sample_image fixture that writes fake jpg bytes to a tmp_path file
- tests/test_server_tagging.py tests the FastAPI /api/tag endpoint using TestClient and monkeypatching
- The tagging_client fixture replaces server.threading.Thread with _ImmediateThread that runs targets synchronously
- Tests verify invalid path returns 400 and server is not left busy
- Tests verify threshold is clamped to 0.0 and max_tags is clamped to 200
- Tests verify accelerator value is passed through to app_run args
- Tests check security headers: X-Frame-Options DENY, X-Content-Type-Options nosniff, Referrer-Policy no-referrer, CSP frame-ancestors 'none'
- Test checks index page uses external script src for CSP compliance

## Concepts
- pytest fixtures
- FastAPI TestClient
- monkeypatching
- security headers
- Content Security Policy (CSP)

## Files
- `tests/conftest.py`
- `tests/test_server_tagging.py`

_Importance: 4 · Confidence: 1_
