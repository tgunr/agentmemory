---
type: FileRead
title: Read tag construction functions in tags.py lines 300-379
description: imgtagplus-fork/imgtagplus/tags.py (623 lines total)
resource: agentmemory://observation/obs_muq2fyq6_2041f0511ab6
tags: ["tag validation and construction", "derived tag vs user tag contract", "confidence validation", "fileread"]
timestamp: 2026-10-01T21:48:24.844000+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 5
confidence: 1
---
# Summary

Read lines 300-379 of tags.py showing tag record constructors. Derived tags carry confidence only; user tags carry confirmed_by and set_at_utc but not confidence; overrides track old/new values with reason and timestamp. File is 623 lines total, content was truncated at line 379.

## Facts
- make_derived_tag validates key via normalize_key, label via label_for, confidence via validate_confidence; returns key, label, confidence; no confirmed_by
- make_user_tag validates axis and value keys, checks confirmed_by against USER_CONFIRMED_BY; returns key, label, confirmed_by, set_at_utc (defaults to _utc_now_iso); no confidence field
- make_override builds override record with old/new value keys, reason, set_at_utc; old defaults to None when axis previously empty
- _utc_now_iso returns current UTC ISO format with microsecond=0
- validate_confidence rejects NaN and values outside [0, 1], raising TaxonomyError

## Concepts
- tag validation and construction
- derived tag vs user tag contract
- confidence validation

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
