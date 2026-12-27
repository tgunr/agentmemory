---
type: FileRead
title: Read tag validation and construction functions in tags.py
description: imgtagplus fork, lines 300-354 of 682 (truncated, continue at offset=355)
resource: agentmemory://observation/obs_muqo0bir_de9a59bf26b7
tags: ["tag validation", "derived tag", "user tag", "confidence validation", "TaxonomyError", "fileread"]
timestamp: 2026-10-02T07:52:06.481118+00:00
source: agentmemory
session_id: 20261002_023304_bccec3
importance: 4
confidence: 1
---
# Summary

Read the middle section of tags.py revealing the tag record constructors. The file distinguishes derived tags (confidence only, no confirmed_by) from user tags (confirmed_by + set_at_utc, no confidence), both validated via TaxonomyError. The read was truncated at line 354 with a hint to continue at offset=355.

## Facts
- validate_confidence (lines ~300-304) rejects NaN via `confidence != confidence` and values outside [0.0, 1.0], raising TaxonomyError
- _utc_now_iso() returns `datetime.now(timezone.utc).replace(microsecond=0).isoformat()`
- make_derived_tag(key, confidence) builds a derived-tag record with key, label, confidence; derived tags carry confidence and must NOT carry confirmed_by
- make_user_tag(axis, key, confirmed_by="user", set_at_utc=None) builds a user-tag record with key, label, confirmed_by, set_at_utc; user tags carry confirmed_by + set_at_utc and must NOT carry confidence
- make_user_tag validates confirmed_by against USER_CONFIRMED_BY and raises TaxonomyError otherwise
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py, 682 total lines, 29290 bytes; read showed lines 300-354, truncated

## Concepts
- tag validation
- derived tag
- user tag
- confidence validation
- TaxonomyError

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 4 · Confidence: 1_
