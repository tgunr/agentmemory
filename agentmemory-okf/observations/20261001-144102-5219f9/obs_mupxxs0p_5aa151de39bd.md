---
type: FileRead
title: Read test_server_tagging.py
description: Tests for imgtagplus server tagging API endpoints
resource: agentmemory://observation/obs_mupxxs0p_5aa151de39bd
tags: ["FastAPI TestClient", "pytest fixtures", "security headers", "Content Security Policy", "thread monkeypatching", "fileread"]
timestamp: 2026-10-01T19:42:17.876615+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 4
confidence: 1
---
# Summary

The test file defines a pytest fixture that replaces threading.Thread with an immediate execution wrapper and mocks server queues, enabling synchronous testing of FastAPI endpoints via TestClient. It covers tagging input validation, parameter clamping, accelerator passthrough, and HTTP security headers including CSP restrictions on inline scripts.

## Facts
- File contains pytest tests for imgtagplus server tagging API
- _ImmediateThread fixture monkeypatches threading.Thread to run targets synchronously
- tagging_client fixture mocks log_queue, progress_queue, _job_lock, and server app_run
- Tests validate /api/tag endpoint with invalid path returns 400 and server not busy
- Threshold -5 clamped to 0.0 and max_tags 10000 clamped to 200
- Security headers tested: X-Frame-Options DENY, X-Content-Type-Options nosniff, Referrer-Policy no-referrer, CSP frame-ancestors 'none'
- Index page test verifies no inline <script> tags for CSP compliance

## Concepts
- FastAPI TestClient
- pytest fixtures
- security headers
- Content Security Policy
- thread monkeypatching

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_tagging.py`

_Importance: 4 · Confidence: 1_
