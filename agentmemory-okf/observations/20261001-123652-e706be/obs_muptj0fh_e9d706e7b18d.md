---
type: FileRead
title: Read first 60 lines of test_server_tagging.py
description: imgtagplus-fork tests for server tagging module
resource: agentmemory://observation/obs_muptj0fh_e9d706e7b18d
tags: ["pytest fixtures", "FastAPI TestClient", "sandbox path validation", "monkeypatching", "imgtagplus server tagging", "fileread"]
timestamp: 2026-10-01T17:38:50.470786+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 3
confidence: 1
---
# Summary

Read the first 60 lines of a 240-line pytest test file for imgtagplus server tagging. The file sets up a tagging_client fixture that monkeypatches the server module for isolated testing, including synchronous thread execution and fake app_run. It includes tests for sandbox path validation, rejecting inputs outside the sandbox with a 403 error.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_tagging.py
- Total lines: 240, file size: 8026 bytes, output truncated at line 60
- Defines _ImmediateThread class that runs targets synchronously instead of spawning threads
- tagging_client fixture monkeypatches server module attributes: FFSA_ENABLED, SANDBOX_ROOT, log_queue, progress_queue, _job_lock, threading.Thread, app_run
- Uses fastapi.testclient.TestClient to test server.app
- test_start_tagging_rejects_input_outside_sandbox asserts 403 response with "Access denied: path outside sandbox" for paths outside sandbox

## Concepts
- pytest fixtures
- FastAPI TestClient
- sandbox path validation
- monkeypatching
- imgtagplus server tagging

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_tagging.py`

_Importance: 3 · Confidence: 1_
