---
type: FileRead
title: Read test_server_tagging.py test suite
description: FastAPI server tagging endpoint tests with monkeypatched synchronous threads
resource: agentmemory://observation/obs_mupzmgys_93400a788f7c
tags: ["FastAPI TestClient", "monkeypatch", "security headers", "CSP", "fileread"]
timestamp: 2026-10-01T20:29:29.566043+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 4
confidence: 1
---
# Summary

Read the server tagging test module covering endpoint validation, argument clamping, accelerator pass-through, and security/CSP headers. The suite uses a synchronous thread stub and a fake app_run to isolate FastAPI handler logic.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_tagging.py
- Imports imgtagplus.server and uses FastAPI TestClient
- _ImmediateThread subclass runs target synchronously on start()
- tagging_client fixture monkeypatches log_queue, progress_queue, _job_lock, job timing fields, threading.Thread, and app_run
- Tests invalid input path returns 400 and leaves is_processing False
- Tests threshold clamped to 0.0 and max_tags clamped to 200 for extreme inputs
- Tests accelerator="cpu" is passed through to app_run args
- Tests security headers: X-Frame-Options DENY, X-Content-Type-Options nosniff, Referrer-Policy no-referrer, CSP frame-ancestors 'none'
- Tests index page has no inline script tags for CSP compliance

## Concepts
- FastAPI TestClient
- monkeypatch
- security headers
- CSP

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_tagging.py`

_Importance: 4 · Confidence: 1_
