---
type: CommandRun
title: Pytest run reports failing test in test_scanner.py
description: process_manage wait on session proc_d672a4162170
resource: agentmemory://observation/obs_muwe6njj_418138f86e56
tags: ["pytest", "test failure", "regex assertion", "Starlette testclient deprecation", "pipeline exit code", "commandrun"]
timestamp: 2026-10-06T08:03:42.892145+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 5
confidence: 1
---
# Summary

A pytest suite was run in the imgtagplus project and completed with exit code 0, though pytest reported a single failure in tests/test_scanner.py::test_scan_missing_path_raises_file_not_found due to a regex pattern mismatch assertion. The reported exit code 0 likely comes from the tail command in the pipeline rather than pytest itself. A Starlette deprecation warning indicates httpx usage with starlette.testclient is deprecated, and the wait timeout was clamped from 420s to 180s.

## Facts
- Command: cd /Users/davec/Desktop/DXF/imgtagplus && .venv/bin/python -m pytest -q 2>&1 | tail -6; echo "== actual exit: $?"
- Session ID: proc_d672a4162170
- Exit code: 0 (likely from tail in pipeline, not pytest itself)
- Failed test: tests/test_scanner.py::test_scan_missing_path_raises_file_not_found
- Failure detail: AssertionError: Regex pattern did not ma... (truncated)
- Warning: StarletteDeprecationWarning about httpx with starlette.testclient; install httpx2 instead
- Timeout clamped from 420s to configured limit of 180s

## Concepts
- pytest
- test failure
- regex assertion
- Starlette testclient deprecation
- pipeline exit code

## Files
- `tests/test_scanner.py`

_Importance: 5 · Confidence: 1_
