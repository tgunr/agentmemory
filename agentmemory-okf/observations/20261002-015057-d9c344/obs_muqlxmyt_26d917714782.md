---
type: FileRead
title: Read tag validation functions in tags.py
description: Lines 281-383 of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
resource: agentmemory://observation/obs_muqlxmyt_26d917714782
tags: ["Python tag validation", "TaxonomyError", "derived tags vs user tags", "confidence validation [0, 1]", "fileread"]
timestamp: 2026-10-02T06:54:02.105583+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 3
confidence: 1
---
# Summary

Read a section of tags.py containing tag record constructors and validators. The code distinguishes derived tags (confidence only) from user tags (confirmed_by + set_at_utc, no confidence), enforcing that humans cannot assign confidence to their own assertions. Validation helpers raise TaxonomyError on invalid input.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
- validate_confidence(value) returns float in [0, 1], rejects NaN and non-numeric input with TaxonomyError
- make_derived_tag(key, confidence) builds a record with key, label, confidence; must NOT carry confirmed_by
- make_user_tag(axis, key, *, confirmed_by="user", set_at_utc=None) builds a record with key, label, confirmed_by, set_at_utc; must NOT carry confidence
- make_deletion(axis, key=None, *, set_at_utc=None) records an axis deletion with optional old key for undo support
- make_override(axis, old, new, *, reason="", set_at_utc=None) builds an override record (function body truncated)
- _utc_now_iso() returns current UTC ISO format string with microseconds zeroed
- TaxonomyError is raised for invalid axis, value, confidence, or confirmed_by inputs

## Concepts
- Python tag validation
- TaxonomyError
- derived tags vs user tags
- confidence validation [0, 1]

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 3 · Confidence: 1_
