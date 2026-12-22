---
type: CommandRun
title: pytest run fails on test_run_vector_file_creates_sibling_png_and_tags_it
description: Ran pytest -x -q in /Users/davec/Desktop/DXF/imgtagplus using .venv/bin/python (Python 3.14)
resource: agentmemory://observation/obs_muwe2ezh_26a38616d08b
tags: ["pytest test failure", "vector file processing", "Starlette testclient deprecation", "commandrun"]
timestamp: 2026-10-06T08:00:25.179056+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 5
confidence: 1
---
# Summary

A pytest run in the ImgTagPlus project failed on test_run_vector_file_creates_sibling_png_and_tags_it in tests/test_app_runtime.py. The -x flag stopped execution after the first failure. Because the command was piped through tail, the reported exit code 0 is from tail, not pytest, so the run must be re-run without piping to get the true result. A Starlette deprecation warning about httpx was also emitted.

## Facts
- Project: ImgTagPlus at /Users/davec/Desktop/DXF/imgtagplus
- Command: .venv/bin/python -m pytest -x -q (piped through tail -25, so exit code 0 is misleading)
- Failing test: tests/test_app_runtime.py::test_run_vector_file_creates_sibling_png_and_tags_it
- Run stopped after first failure (-x flag)
- App run summary: 1 image processed, 0 errors, runtime 00:00:00
- Log file: /Users/davec/Desktop/DXF/imgtagplus/imgtagplus_20261006_030024.log
- XMP output dir: /private/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/pytest-of-davec/pytest-8/test_run_vector_file_creates_s0
- Warning: StarletteDeprecationWarning — httpx with starlette.testclient is deprecated, install httpx2
- Full pytest output was truncated by tail; real exit code unknown, must re-run without pipe

## Concepts
- pytest test failure
- vector file processing
- Starlette testclient deprecation

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/tests/test_app_runtime.py`
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus_20261006_030024.log`

_Importance: 5 · Confidence: 1_
