---
type: FileRead
title: Read server tagging API tests
description: Test file covers /api/tag validation, parameter clamping, accelerator passthrough, and security headers.
resource: agentmemory://observation/obs_muq02r5z_b46ccba94c07
tags: ["FastAPI TestClient", "pytest fixture monkeypatch", "image tagging API", "CSP security headers", "threading queue job handling", "fileread"]
timestamp: 2026-10-01T20:42:09.279271+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 2
confidence: 1
---
# Summary

The agent read a pytest file for the imgtagplus FastAPI server tagging endpoint. The tests exercise validation and parameter clamping for /api/tag, accelerator passthrough, security headers, and CSP-friendly external scripts on the index page. The captured output is truncated, so only the first several tests and partial index assertions are known.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_tagging.py
- Imports include queue, threading, datetime, pathlib.Path, pytest, fastapi.testclient.TestClient, and imgtagplus.server as server.
- The tagging_client fixture monkeypatches server log_queue and progress_queue with queue.Queue instances, resets _job_lock, _job_started_at, _job_started_monotonic, and _last_job_runtime_seconds, and replaces threading.Thread with _ImmediateThread which runs the target synchronously.
- It monkeypatches server.app_run with fake_run that captures args and returns 0; the fixture returns a TestClient(server.app), a tmp work directory, and captured args.
- test_start_tagging_invalid_path_does_not_leave_server_busy expects POST /api/tag with a missing input path to return 400 with detail "Invalid or non-existent path: {missing_path}" and /api/status is_processing false.
- test_start_tagging_clamps_threshold_and_max_tags expects threshold -5 to become 0.0 and max_tags 10_000 to become 200, with status started and a parseable started_at timestamp.
- test_start_tagging_passes_manual_accelerator expects POST /api/tag with accelerator "cpu" to return status started and captured args.accelerator == "cpu".
- test_security_headers_are_added_to_api_responses expects X-Frame-Options DENY, X-Content-Type-Options nosniff, Referrer-Policy no-referrer, and Content-Security-Policy containing frame-ancestors 'none'.
- test_index_uses_external_scripts_for_csp expects GET / to return 200, not contain a literal <script> tag, and the remaining assertions are in the truncated portion.
- The read output is truncated after line 110, so later test assertions are unknown.

## Concepts
- FastAPI TestClient
- pytest fixture monkeypatch
- image tagging API
- CSP security headers
- threading queue job handling

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_tagging.py`

_Importance: 2 · Confidence: 1_
