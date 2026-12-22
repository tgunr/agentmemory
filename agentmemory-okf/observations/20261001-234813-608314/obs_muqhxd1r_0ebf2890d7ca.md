---
type: FileRead
title: Read taxonomy constants from tags.py lines 219-268
description: imgtagplus-fork tagging module, 682 total lines, truncated at line 268
resource: agentmemory://observation/obs_muqhxd1r_0ebf2890d7ca
tags: ["taxonomy constants", "allowed value lists per axis", "UPPER_SNAKE keys", "tag validation", "DXF imgtagplus", "fileread"]
timestamp: 2026-10-02T05:01:50.797486+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 5
confidence: 1
---
# Summary

Read lines 219-268 of tags.py, revealing the core taxonomy configuration: allowed value lists per axis, confidence and hash thresholds, the TaxonomyError exception, and the label_for helper. The read was truncated at line 268, so validate_axis_key() and subsequent code remain unread. This establishes the canonical tag vocabulary used throughout the imgtagplus tagging system.

## Facts
- VALUE_LIST_BY_AXIS defines allowed UPPER_SCAN keys per axis: process, geometry_kind, material_family, machine_context, output_intent
- DERIVED_CONFIDENCE_THRESHOLD = 0.25; tags below this are not emitted as derived process tags
- FEEDBACK_HASH_PREFIX_LEN = 8 for bucketing similar files by leading hash characters
- TaxonomyError extends ValueError for tag/axis/payload contract violations
- label_for() converts canonical UPPER_SCAN keys to Title Case human labels (e.g., POCKET_MILL → Pocket Mill)
- validate_axis_key() function begins at line 268 (not fully shown)

## Concepts
- taxonomy constants
- allowed value lists per axis
- UPPER_SNAKE keys
- tag validation
- DXF imgtagplus

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
