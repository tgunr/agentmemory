---
type: file_edit
title: Removed preserve=False parameter from write_tag_sidecar call in test
description: test_tag_crud.py patch
resource: agentmemory://observation/obs_muqhw3t3_6cd5a02314fa
tags: ["test tag sidecar", "function parameter removal", "file_edit"]
timestamp: 2026-10-02T05:00:52.164894+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 5
confidence: 1
---
# Summary

A patch removed the preserve=False keyword argument from a write_tag_sidecar invocation in the test file test_tag_crud.py. The derived_tags parameter remains unchanged. The edit succeeded and passed linting.

## Facts
- Removed preserve=False argument from write_tag_sidecar() call in /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_tag_crud.py
- Kept derived_tags={"process": {"key": "ENGRAVE", "confidence": 0.95}} unchanged
- Patch applied successfully with lint status ok

## Concepts
- test tag sidecar
- function parameter removal

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_tag_crud.py`

_Importance: 5 · Confidence: 1_
