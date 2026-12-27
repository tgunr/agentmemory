---
type: file_edit
title: Added missing @patch("imgtagplus.app.Monitor") decorator to test
description: tests/test_app_runtime.py - test_run_use_png_false_skips_vector_without_errors
resource: agentmemory://observation/obs_muwe4dl7_12e236e4a4bc
tags: ["unittest.mock patch decorator", "test fixture argument mismatch", "file_edit"]
timestamp: 2026-10-06T08:01:56.680165+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 5
confidence: 1
---
# Summary

A missing decorator caused a mismatch between the test function's parameters (mock_scan, mock_monitor_cls) and its applied patches. The fix adds @patch("imgtagplus.app.Monitor") so both mock arguments are properly supplied, preventing a runtime argument-count error during test collection.

## Facts
- Missing @patch("imgtagplus.app.Monitor") decorator was added above @patch("imgtagplus.app.scan")
- Test function signature already declared mock_monitor_cls and mock_scan parameters, but only mock_scan was patched
- Two blank lines added between preceding test and the decorated function for PEP8 spacing
- File: /Users/davec/Desktop/DXF/imgtagplus/tests/test_app_runtime.py

## Concepts
- unittest.mock patch decorator
- test fixture argument mismatch

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/tests/test_app_runtime.py`

_Importance: 5 · Confidence: 1_
