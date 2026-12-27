---
type: file_edit
title: Remove outside-sandbox tagging test and update fixture return
description: tests/test_server_tagging.py
resource: agentmemory://observation/obs_mupuyeio_75e38d95889f
tags: ["FastAPI TestClient", "sandbox path validation", "tagging server tests", "file_edit"]
timestamp: 2026-10-01T18:18:48.190247+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

The edit removed a now-obsolete outside-sandbox rejection test and aligned the fixture's returned directory variable with work_dir. This keeps the tagging server tests consistent with the current fixture implementation.

## Facts
- Removed test_start_tagging_rejects_input_outside_sandbox, which asserted a 403 response for paths outside the sandbox.
- Changed the tagging_client fixture return from TestClient(server.app), sandbox_root, captured to TestClient(server.app), work_dir, captured.
- Lint passed after the edit.

## Concepts
- FastAPI TestClient
- sandbox path validation
- tagging server tests

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_tagging.py`

_Importance: 5 · Confidence: 1_
