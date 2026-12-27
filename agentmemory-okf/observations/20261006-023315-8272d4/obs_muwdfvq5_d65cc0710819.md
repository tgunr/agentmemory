---
type: FileRead
title: Read server tagging test file
description: tests/test_server_tagging.py
resource: agentmemory://observation/obs_muwdfvq5_d65cc0710819
tags: ["FastAPI testing", "sandbox path validation", "monkeypatching", "threshold clamping", "fileread"]
timestamp: 2026-10-06T07:42:53.785359+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 2
confidence: 1
---
# Summary

Read the server tagging test suite which verifies the /api/tag endpoint's sandbox enforcement, validation, clamping, and accelerator handling. Tests run tagging synchronously via a fake thread and capture run args to assert behavior.

## Facts
- Tests FastAPI /api/tag endpoint using TestClient with monkeypatched server module
- Uses _ImmediateThread to run background jobs synchronously in tests
- Validates sandbox path restrictions: input/output paths outside sandbox return 403
- Invalid or non-existent input path returns 400 and leaves is_processing False
- Clamps threshold to 0.0 and max_tags to 200 when out of range
- Monkeypatches FFSA_ENABLED, SANDBOX_ROOT, queues, locks, and app_run

## Concepts
- FastAPI testing
- sandbox path validation
- monkeypatching
- threshold clamping

## Files
- `tests/test_server_tagging.py`

_Importance: 2 · Confidence: 1_
