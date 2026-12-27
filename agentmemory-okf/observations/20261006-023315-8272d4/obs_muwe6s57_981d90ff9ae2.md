---
type: CommandRun
title: Test failure: regex mismatch on FileNotFoundError message
description: pytest test_scanner.py::test_scan_missing_path_raises_file_not_found
resource: agentmemory://observation/obs_muwe6s57_981d90ff9ae2
tags: ["pytest", "FileNotFoundError", "regex matching", "error message assertion", "unit testing", "commandrun"]
timestamp: 2026-10-06T08:03:48.855869+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 4
confidence: 1
---
# Summary

A pytest test verifying that scanning a missing path raises FileNotFoundError failed because the actual error message includes "on scan does not exist" plus the file path, which does not match the expected regex pattern "Input path does not exist". The test assertion at tests/test_scanner.py:50 needs to be updated to match the actual error message format.

## Facts
- Expected regex pattern: 'Input path does not exist'
- Actual error message: 'Input path on scan does not exist: /private/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/pytest-of-davec/pytest-14/test_scan_missing_path_raises_0/missing.jpg'
- Test failed at tests/test_scanner.py:50
- Command ran in /Users/davec/Desktop/DXF/imgtagplus using .venv/bin/python

## Concepts
- pytest
- FileNotFoundError
- regex matching
- error message assertion
- unit testing

## Files
- `tests/test_scanner.py`

_Importance: 4 · Confidence: 1_
