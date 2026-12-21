---
type: FileRead
title: Read first 100 lines of test_server_tagging.py (truncated at 240 lines)
description: /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_tagging.py
resource: agentmemory://observation/obs_mupu59hi_bd79341fc943
tags: ["pytest fixtures", "FastAPI TestClient", "monkeypatching", "sandbox path validation", "fileread"]
timestamp: 2026-10-01T17:56:08.641960+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 4
confidence: 1
---
# Summary

Read the first 100 lines of a pytest test file for imgtagplus server tagging. The tests use a tagging_client fixture that isolates the FastAPI app by monkeypatching server module globals and replacing threading.Thread with an immediate execution stub. Coverage includes sandbox access control for input and output paths, invalid path responses without leaving the server busy, and input parameter clamping. File is truncated; remaining 140 lines unread.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_tagging.py
- Total lines: 240, file size: 8026 bytes, only lines 1-100 shown due to truncation
- Pytest test module importing imgtagplus.server and using fastapi.testclient.TestClient
- Fixture tagging_client monkeypatches server.FFSA_ENABLED, SANDBOX_ROOT, log_queue, progress_queue, _job_lock, threading.Thread, app_run
- Tests validate sandbox path rejection (403), invalid path handling (400), output_dir sandbox enforcement, and threshold/max_tags clamping

## Concepts
- pytest fixtures
- FastAPI TestClient
- monkeypatching
- sandbox path validation

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_tagging.py`

_Importance: 4 · Confidence: 1_
