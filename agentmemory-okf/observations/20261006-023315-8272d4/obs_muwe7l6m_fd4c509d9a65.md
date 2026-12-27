---
type: CommandRun
title: Pytest run fails on test_scan_includes_vector_formats
description: Ran pytest on tests/test_scanner.py tests/test_server_images.py tests/test_vector_render.py in /Users/davec/Desktop/DXF/imgtagplus
resource: agentmemory://observation/obs_muwe7l6m_fd4c509d9a65
tags: ["pytest", "AssertionError", "DXF scanner test", "commandrun"]
timestamp: 2026-10-06T08:04:26.489844+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 5
confidence: 1
---
# Summary

A pytest invocation across three test modules reported a failure in tests/test_scanner.py::test_scan_includes_vector_formats with an AssertionError. Because the command piped through tail, the visible exit_code 0 belongs to tail, not pytest, so the run must be re-run without piping to confirm the real exit code and full assertion details.

## Facts
- Command: .venv/bin/python -m pytest tests/test_scanner.py tests/test_server_images.py tests/test_vector_render.py -q
- Test failure: tests/test_scanner.py::test_scan_includes_vector_formats - AssertionError
- Exit code shown was 0, but hint warns it is from tail pipeline, not pytest; actual run should be treated as FAILED
- Output was truncated by tail -5; full details saved to a file

## Concepts
- pytest
- AssertionError
- DXF scanner test

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/tests/test_scanner.py`
- `/Users/davec/Desktop/DXF/imgtagplus/tests/test_server_images.py`
- `/Users/davec/Desktop/DXF/imgtagplus/tests/test_vector_render.py`

_Importance: 5 · Confidence: 1_
