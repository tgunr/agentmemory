---
type: FileRead
title: Read make_user_tag and make_override in tags.py
description: imgtagplus-fork taxonomy tag construction (lines 326-379 of 623)
resource: agentmemory://observation/obs_muq2z6sq_34aeda442d77
tags: ["User tag validation", "Override record construction", "Taxonomy validation", "Python factory functions", "fileread"]
timestamp: 2026-10-01T22:03:21.765425+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 4
confidence: 1
---
# Summary

Read lines 326-379 of tags.py, exposing the make_user_tag and make_override factory functions. These enforce the imgtagplus taxonomy contract: user tags carry confirmed_by and set_at_utc but never confidence, while overrides record an old-to-new axis value transition with an optional reason. Both validate axis and value keys before constructing records.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py, 623 total lines, 27168 bytes
- make_user_tag(axis, key, *, confirmed_by="user", set_at_utc=None) builds a validated user-tag record; confirmed_by must be in USER_CONFIRMED_BY else raises TaxonomyError
- User tags must NOT carry confidence; contract forbids assigning confidence to a human assertion
- make_override(axis, old, new, *, reason="", set_at_utc=None) builds a validated user-override record; new validated via validate_value_key, old normalized via normalize_key if not None
- Read truncated at line 379; hint suggests continuing at offset=380

## Concepts
- User tag validation
- Override record construction
- Taxonomy validation
- Python factory functions

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 4 · Confidence: 1_
