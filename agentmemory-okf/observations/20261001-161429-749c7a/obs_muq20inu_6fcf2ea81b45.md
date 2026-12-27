---
type: FileRead
title: Read tag record factory functions in tags.py
description: imgtagplus-fork/imgtagplus/tags.py lines 305-379
resource: agentmemory://observation/obs_muq20inu_6fcf2ea81b45
tags: ["tag record factory", "validated tag schema", "Python dict constructors", "fileread"]
timestamp: 2026-10-01T21:36:24.181692+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 5
confidence: 1
---
# Summary

Read the middle section of tags.py which defines factory functions for creating validated tag records: derived tags, user tags, and overrides. The module enforces a strict schema separation where derived tags carry confidence but not confirmed_by, while user tags carry confirmed_by and set_at_utc but not confidence. This is core tag-contract logic in the imgtagplus-fork project.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
- Total lines: 623; read offset 305 with limit 75, showing lines 305-379
- _utc_now_iso() returns current UTC ISO timestamp with microseconds zeroed
- make_derived_tag(key, confidence) builds derived-tag dict with key, label, confidence; explicitly must NOT carry confirmed_by
- make_user_tag(axis, key, *, confirmed_by="user", set_at_utc=None) builds user-tag dict with key, label, confirmed_by, set_at_utc; explicitly must NOT carry confidence
- make_override(axis, old, new, *, reason="", set_at_utc=None) builds override dict with old, new, reason, set_at_utc
- Validation helpers used: normalize_key, label_for, validate_confidence, validate_axis_key, validate_value_key
- make_user_tag validates confirmed_by against USER_CONFIRMED_BY and raises TaxonomyError on invalid value
- merge_tags function definition begins at line 379 (truncated)

## Concepts
- tag record factory
- validated tag schema
- Python dict constructors

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
