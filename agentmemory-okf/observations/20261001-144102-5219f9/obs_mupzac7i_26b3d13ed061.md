---
type: FileRead
title: Read test_server_tagging.py test suite
description: Tests for FastAPI server tagging endpoints, security headers, and CSP
resource: agentmemory://observation/obs_mupzac7i_26b3d13ed061
tags: ["FastAPI TestClient", "security headers", "CSP", "pytest monkeypatching", "fileread"]
timestamp: 2026-10-01T20:20:03.529252+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 4
confidence: 1
---
# Summary

Read the tagging server test file which validates tagging endpoint behavior (path validation, threshold/max_tags clamping, accelerator passthrough), security headers, and CSP compliance with external scripts only.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_tagging.py
- Uses pytest with FastAPI TestClient against imgtagplus.server.app
- Fixture monkeypatches server queues, locks, threading.Thread to _ImmediateThread (synchronous), and app_run to fake_run capturing args
- test_start_tagging_invalid_path_does_not_leave_server_busy: POST /api/tag with missing path returns 400 with detail "Invalid or non-existent path: {missing_path}" and status is_processing False
- test_start_tagging_clamps_threshold_and_max_tags: threshold -5 clamps to 0.0, max_tags 10000 clamps to 200
- test_start_tagging_passes_manual_accelerator: accelerator "cpu" passed through to args
- test_security_headers_are_added_to_api_responses: X-Frame-Options DENY, X-Content-Type-Options nosniff, Referrer-Policy no-referrer, CSP contains frame-ancestors 'none'
- test_index_uses_external_scripts_for_csp: GET / returns 200 and contains no inline <script> tags

## Concepts
- FastAPI TestClient
- security headers
- CSP
- pytest monkeypatching

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_tagging.py`

_Importance: 4 · Confidence: 1_
