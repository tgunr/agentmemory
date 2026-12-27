---
type: FileRead
title: Read tag validation and merge logic in tags.py
description: imgtagplus-fork/tags.py lines 300-399
resource: agentmemory://observation/obs_muq2r7gg_ccc5224e2dbd
tags: ["tag validation", "derived tags", "user tags", "tag overrides", "merge precedence", "confidence validation", "taxonomy contract", "fileread"]
timestamp: 2026-10-01T21:57:09.372983+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 6
confidence: 1
---
# Summary

Read the middle section of tags.py which defines tag factory functions (make_derived_tag, make_user_tag, make_override) and the start of merge_tags. The code enforces a strict contract: derived tags carry confidence but never confirmed_by, user tags carry confirmed_by and timestamp but never confidence, and overrides track value changes. merge_tags resolves effective image classification with a four-level precedence where user deletions are sticky.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
- validate_confidence rejects NaN and values outside [0, 1], raising TaxonomyError
- _utc_now_iso returns current UTC ISO timestamp with microsecond=0
- make_derived_tag builds records with key, label, confidence; confirmed_by is forbidden
- make_user_tag builds records with key, label, confirmed_by, set_at_utc; confidence is forbidden
- make_override records old/new axis values, reason, and set_at_utc
- merge_tags precedence: user_tags (confirmed_by=user) > user_overrides > user_tags (unvetted/taxonomy_owner) > derived_tags (below threshold suppressed)
- user_deletions are sticky and prevent re-emission from derived tags
- merge_tags returns {} when nothing survives; contract forbids synthesizing UNCATEGORIZED

## Concepts
- tag validation
- derived tags
- user tags
- tag overrides
- merge precedence
- confidence validation
- taxonomy contract

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 6 · Confidence: 1_
