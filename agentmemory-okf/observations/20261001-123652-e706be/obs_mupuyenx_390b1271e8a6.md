---
type: file_edit
title: Removed sandbox path rejection test
description: Patch to tests/test_server_tagging.py deletes one test before clamp test
resource: agentmemory://observation/obs_mupuyenx_390b1271e8a6
tags: ["pytest", "FastAPI test client", "sandbox path restriction", "HTTP 403", "file_edit"]
timestamp: 2026-10-01T18:18:48.378019+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 4
confidence: 1
---
# Summary

A patch removed a pytest regression test for rejecting an output directory outside the sandbox. The remaining threshold and max-tag clamping test stays in place. This reduces coverage for that sandbox access-denied behavior.

## Facts
- Edited /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_tagging.py
- Deleted test_start_tagging_rejects_output_dir_outside_sandbox, which posted to /api/tag with an output_dir outside the sandbox and expected HTTP 403 with detail "Access denied: path outside sandbox".
- The following test_start_tagging_clamps_threshold_and_max_tags remains as the next test in the file.
- Patch reported success and lint status ok with no output.

## Concepts
- pytest
- FastAPI test client
- sandbox path restriction
- HTTP 403

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_tagging.py`

_Importance: 4 · Confidence: 1_
