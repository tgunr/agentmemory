---
type: FileRead
title: Read tag factory functions in tags.py lines 305-380
description: imgtagplus-fork/imgtagplus/tags.py
resource: agentmemory://observation/obs_muq2cabq_415a8066f4c6
tags: ["tag factory functions", "derived tag vs user tag contract", "TaxonomyError validation", "Python type hints", "fileread"]
timestamp: 2026-10-01T21:45:33.253062+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 4
confidence: 1
---
# Summary

Read lines 305-380 of tags.py revealing the tag record factory functions that enforce the contract between derived tags (confidence only) and user tags (confirmed_by + set_at_utc only), plus override records. This establishes the validation boundaries for the tagging taxonomy system.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py, total 623 lines, 27168 bytes
- _utc_now_iso() returns datetime.now(timezone.utc) with microseconds removed, ISO formatted
- make_derived_tag(key, confidence) returns {key, label, confidence}; raises TaxonomyError if key normalizes to empty; must NOT carry confirmed_by
- make_user_tag(axis, key, confirmed_by="user", set_at_utc=None) returns {key, label, confirmed_by, set_at_utc}; validated against USER_CONFIRMED_BY; must NOT carry confidence
- make_override(axis, old, new, reason="", set_at_utc=None) returns {old, new, reason, set_at_utc}; new validated via validate_value_key, old normalized if not None
- merge_tags function definition begins at line 379
- Helper functions used: normalize_key, label_for, validate_confidence, validate_axis_key, validate_value_key; exception TaxonomyError

## Concepts
- tag factory functions
- derived tag vs user tag contract
- TaxonomyError validation
- Python type hints

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 4 · Confidence: 1_
