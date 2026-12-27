---
type: FileRead
title: Read test_server_tagging.py test suite
description: Tests for /api/tag endpoint sandbox validation and parameter clamping
resource: agentmemory://observation/obs_mupuy5jt_1bc6ced13428
tags: ["FastAPI testing", "sandbox path validation", "parameter clamping", "pytest monkeypatch", "fileread"]
timestamp: 2026-10-01T18:18:36.562428+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 4
confidence: 1
---
# Summary

Read the tagging server test suite covering sandbox path enforcement, invalid path handling, parameter clamping, and accelerator passthrough. These tests validate security boundaries and job lifecycle behavior of the /api/tag endpoint.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_tagging.py
- Uses FastAPI TestClient against server.app with monkeypatched sandbox root, queues, and threading
- _ImmediateThread runs target synchronously to make async jobs testable
- Tests reject input paths outside sandbox with 403 "Access denied: path outside sandbox"
- Tests reject output_dir outside sandbox with 403
- Tests invalid/non-existent path returns 400 and leaves is_processing False
- Tests threshold clamping: threshold=-5 becomes 0.0, max_tags=10000 becomes 200
- Tests manual accelerator passthrough to app_run args
- monkeypatches server.FFSA_ENABLED=False, SANDBOX_ROOT, log_queue, progress_queue, _job_lock, timing state, and threading.Thread

## Concepts
- FastAPI testing
- sandbox path validation
- parameter clamping
- pytest monkeypatch

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_tagging.py`

_Importance: 4 · Confidence: 1_
