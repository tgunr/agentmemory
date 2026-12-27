---
type: FileRead
title: Read taxonomy validation module in tags.py
description: Lines 256-285 of 623 in imgtagplus/tags.py
resource: agentmemory://observation/obs_muq2o5tx_de0e02db84b7
tags: ["Python taxonomy validation", "custom exception handling", "axis and value key validation", "imgtagplus tag system", "fileread"]
timestamp: 2026-10-01T21:54:47.298624+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 3
confidence: 1
---
# Summary

Read a truncated excerpt of the taxonomy validation module in tags.py, showing TaxonomyError exception and functions for validating axis and value keys. The file is 623 lines total; this view covered lines 256-285 and requires offset=286 to continue. This module enforces canonical naming for tags in the imgtagplus fork.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
- File size: 27168 bytes, total lines: 623
- Read lines 256-285; truncated, continuation at offset=286
- Class TaxonomyError(ValueError) raised for tag, axis, or payload violations
- label_for(key) converts canonical key (e.g., POCKET_MILL) to human label via title case
- validate_axis_key(axis) returns canonical axis name or raises TaxonomyError using AXES and _AXIS_LOOKUP
- validate_value_key(axis, value) validates per-axis allowed values via VALUE_LIST_BY_AXIS
- Dependencies referenced: normalize_key, AXES, _AXIS_LOOKUP, VALUE_LIST_BY_AXIS

## Concepts
- Python taxonomy validation
- custom exception handling
- axis and value key validation
- imgtagplus tag system

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 3 · Confidence: 1_
