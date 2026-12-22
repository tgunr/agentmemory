---
type: FileRead
title: Read test_server_tagging.py lines 1-95
description: Pytest tests for imgtagplus server tagging endpoint
resource: agentmemory://observation/obs_muokjb9b_b68acbc4650e
tags: ["pytest", "FastAPI TestClient", "monkeypatching", "sandbox security", "API endpoint testing", "fileread"]
timestamp: 2026-09-30T20:39:21.788445+00:00
source: agentmemory
session_id: 20260930_153626_3a0474
importance: 3
confidence: 1
---
# Summary

Read the first 95 lines of test_server_tagging.py, a pytest test suite for the imgtagplus FastAPI tagging endpoint. The tagging_client fixture monkeypatches server state and threading to execute jobs synchronously, enabling deterministic tests. Tests verify sandbox path containment (403 for paths outside sandbox), proper 400 handling for missing paths without leaving the server busy, output directory sandbox validation, and clamping of threshold/max_tags parameters.

## Facts
- Path: /Users/davec/Desktop/DXF/imgtagplus/tests/test_server_tagging.py
- Total lines: 240, file size: 8026 bytes; output truncated at line 95
- Tests use FastAPI TestClient and pytest fixtures to test /api/tag endpoint
- tagging_client fixture monkeypatches server globals: FFSA_ENABLED, SANDBOX_ROOT, log_queue, progress_queue, _job_lock, _job_started_at, _job_started_monotonic, _last_job_runtime_seconds
- threading.Thread is replaced with _ImmediateThread so jobs run synchronously in tests
- server.app_run is replaced with fake_run capturing args and returning 0
- test_start_tagging_rejects_input_outside_sandbox asserts 403 "Access denied: path outside sandbox"
- test_start_tagging_invalid_path_does_not_leave_server_busy asserts 400 and is_processing is False
- test_start_tagging_rejects_output_dir_outside_sandbox asserts 403 for output_dir outside sandbox
- test_start_tagging_clamps_threshold_and_max_tags tests threshold=-5 and max_tags=10000

## Concepts
- pytest
- FastAPI TestClient
- monkeypatching
- sandbox security
- API endpoint testing

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/tests/test_server_tagging.py`

_Importance: 3 · Confidence: 1_
