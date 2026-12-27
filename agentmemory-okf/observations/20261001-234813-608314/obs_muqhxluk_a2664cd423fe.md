---
type: file_edit
title: Update tag CRUD tests to OPEN_CONTOUR and hash prefix bucketing
description: Patch applied to test_tag_crud.py with LSP diagnostic for undefined normalize_key
resource: agentmemory://observation/obs_muqhxluk_a2664cd423fe
tags: ["unit testing", "test patch", "Pyright", "undefined variable", "feedback artifact", "hash prefix bucketing", "file_edit"]
timestamp: 2026-10-02T05:02:02.202169+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 5
confidence: 1
---
# Summary

A patch updated tests in test_tag_crud.py to replace "PROFILE" with "OPEN_CONTOUR" as the confirmed geometry kind, changed the derived tag from "POCKET" to "TEXT_BLOCK", added a source assertion, and tightened hash prefix bucketing tests. Lint passes but Pyright reports normalize_key as undefined at the new assertion.

## Facts
- Modified file: /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_tag_crud.py
- Changed confirmed geometry_kind key from "PROFILE" to "OPEN_CONTOUR" in feedback tests
- Changed derived geometry_kind key from "POCKET" to "TEXT_BLOCK" in scan-time feedback test
- Added assertion resolved["geometry_kind"]["source"] == "user_confirmed"
- Updated hash pattern test to expect exact "A1B2C3D4*" and use normalize_key("a1b2c3d4e5f6")
- Lint status: ok
- LSP error: "normalize_key" is not defined [reportUndefinedVariable] at line 317 column 12

## Concepts
- unit testing
- test patch
- Pyright
- undefined variable
- feedback artifact
- hash prefix bucketing

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_tag_crud.py`

_Importance: 5 · Confidence: 1_
