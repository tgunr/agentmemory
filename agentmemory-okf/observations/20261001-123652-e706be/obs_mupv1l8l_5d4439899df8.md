---
type: file_edit
title: Rename sandbox_root to work_dir in test_server_tagging.py
description: Patch replaced the unpacking variable in two tests, but body still references sandbox_root
resource: agentmemory://observation/obs_mupv1l8l_5d4439899df8
tags: ["Python pytest fixture unpacking", "Pyright reportUndefinedVariable", "variable rename refactor", "test_server_tagging", "file_edit"]
timestamp: 2026-10-01T18:21:16.867999+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 4
confidence: 1
---
# Summary

An automated patch renamed the fixture return variable from sandbox_root to work_dir in two tests of the tagging server test suite. The test bodies were not updated, leaving sandbox_root references that now trigger Pyright undefined-variable errors. The file likely needs the body references switched to work_dir to resolve the diagnostics.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_tagging.py
- Patch used replace_all=true, changing "client, sandbox_root, captured = tagging_client" to "client, work_dir, captured = tagging_client" in two test functions (test_start_tagging_clamps_threshold_and_max_tags and test_start_tagging_passes_manual_accelerator)
- Body lines still use "image_path = sandbox_root / \"photo.jpg\"", so Pyright reports ERROR [59:18] and [77:18] "sandbox_root" is not defined [reportUndefinedVariable]
- Lint status is ok, but LSP diagnostics show two undefined-variable errors from the mismatch

## Concepts
- Python pytest fixture unpacking
- Pyright reportUndefinedVariable
- variable rename refactor
- test_server_tagging

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_tagging.py`

_Importance: 4 · Confidence: 1_
