---
type: FileRead
title: Read tag validation functions in tags.py
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py lines 283-379
resource: agentmemory://observation/obs_muq1iwni_70e89582d507
tags: ["tag validation", "derived tags", "user tags", "confidence scoring", "taxonomy", "fileread"]
timestamp: 2026-10-01T21:22:42.506556+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 4
confidence: 1
---
# Summary

The agent read lines 283-379 of tags.py, revealing the taxonomy validation layer for derived tags, user tags, and overrides. These functions enforce the contract that derived tags carry confidence but not confirmed_by, while user tags carry confirmed_by but not confidence. The read also captured the start of merge_tags, suggesting tag merging logic follows.

## Facts
- validate_confidence(value) returns float in [0,1], rejects NaN and non-numeric input with TaxonomyError
- make_derived_tag(key, confidence) builds a validated derived-tag record carrying key, label, confidence; must NOT carry confirmed_by
- make_user_tag(axis, key, confirmed_by="user", set_at_utc=None) builds a user-tag record with confirmed_by and set_at_utc; must NOT carry confidence
- make_override(axis, old, new, reason="", set_at_utc=None) builds an override record with old/new/reason/set_at_utc; new must be a legal axis value
- merge_tags function begins at line 379 with derived_tags, user_tags, user_overrides parameters

## Concepts
- tag validation
- derived tags
- user tags
- confidence scoring
- taxonomy

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 4 · Confidence: 1_
