---
type: CommandRun
title: Pytest failure in imgtagplus runtime tests
description: Ran tests/test_app_runtime.py; one test failed, but piped exit code masked it
resource: agentmemory://observation/obs_muwe4pn8_0c2265463d4e
tags: ["pytest", "test failure", "shell pipeline exit code masking", "commandrun"]
timestamp: 2026-10-06T08:02:12.306674+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 5
confidence: 1
---
# Summary

A pytest run on the imgtagplus project's app runtime tests produced one failure: test_run_use_png_false_with_existing_sibling_still_tags. Because the command output was piped through tail, the exit code of 0 reflects tail, not pytest, so the failure was masked. The test suite needs to be re-run without piping to capture the real exit code and full failure details.

## Facts
- Project path: /Users/davec/Desktop/DXF/imgtagplus
- Command: .venv/bin/python -m pytest tests/test_app_runtime.py -q (piped through tail -8)
- Failed test: tests/test_app_runtime.py::test_run_use_png_false_with_existing_sibling_still_tags
- Reported exit_code 0 is from tail, not pytest; run must be treated as FAILED
- Log file written: imgtagplus_20261006_030211.log
- Hint: re-run without pipe to get real pytest exit code and full output

## Concepts
- pytest
- test failure
- shell pipeline exit code masking

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/tests/test_app_runtime.py`
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus_20261006_030211.log`

_Importance: 5 · Confidence: 1_
