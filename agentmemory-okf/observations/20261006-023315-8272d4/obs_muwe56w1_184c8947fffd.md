---
type: CommandRun
title: ImgTagPlus runtime test fails: existing sibling PNG not used
description: pytest test_run_use_png_false_with_existing_sibling_still_tags assertion failure
resource: agentmemory://observation/obs_muwe56w1_184c8947fffd
tags: ["pytest", "DXF image tagging", "existing sibling PNG reuse", "commandrun"]
timestamp: 2026-10-06T08:02:34.655397+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 5
confidence: 1
---
# Summary

A pytest runtime test for ImgTagPlus failed because when use_png is false and an existing sibling PNG should be used, the tagged list returned empty instead of containing "part.dxf". The test expected one image to be processed but zero were processed, indicating the existing sibling PNG reuse logic is not functioning correctly.

## Facts
- Test: tests/test_app_runtime.py::test_run_use_png_false_with_existing_sibling_still_tags
- AssertionError: existing sibling PNG must still be used
- Expected tagged == ["part.dxf"], got []
- Images processed: 0 / 1, Errors: 0, Runtime: 00:00:00
- No XMP files written
- Log file: /Users/davec/Desktop/DXF/imgtagplus/imgtagplus_20261006_030234.log

## Concepts
- pytest
- DXF image tagging
- existing sibling PNG reuse

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/tests/test_app_runtime.py`

_Importance: 5 · Confidence: 1_
