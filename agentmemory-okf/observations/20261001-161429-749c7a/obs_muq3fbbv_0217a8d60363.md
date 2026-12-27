---
type: FileRead
title: Read merge_tags function in tags.py (lines 379-426)
description: Partial read of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py showing tag resolution precedence logic
resource: agentmemory://observation/obs_muq3fbbv_0217a8d60363
tags: ["tag merging precedence", "confirmed_by provenance", "sticky deletions", "confidence threshold", "Python typing generics Mapping/Iterable", "fileread"]
timestamp: 2026-10-01T22:15:54.122819+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 6
confidence: 1
---
# Summary

A partial read of the tag-merging module revealed the precedence rules and sticky-deletion behavior for image classification. This is core logic for combining machine-derived tags with user confirmations and overrides, and it matters for understanding how final labels are chosen and how deletions persist.

## Facts
- File is tags.py in the imgtagplus-fork project, total 623 lines, 27168 bytes; read offset 379 limit 48 showing lines 379-426.
- Defines merge_tags(derived_tags, user_tags, user_overrides, user_deletions) resolving effective classification per image axis, returning dict[str, dict[str, Any]].
- Documented precedence per axis (highest wins): 1) user_tags with confirmed_by "user", 2) user_overrides, 3) user_tags with confirmed_by "unvetted" or "taxonomy_owner", 4) derived_tags suppressed below DERIVED_CONFIDENCE_THRESHOLD.
- Axis keys listed in user_deletions are dropped and NOT re-emitted from derived tags; human deletion is sticky.
- Returns {} when nothing survives; contract forbids synthesizing an UNCATEGORIZED placeholder.
- Implementation copies inputs via dict(), normalizes deletion keys with normalize_key(), iterates over AXES, and assigns confirmed_user/unvetted_user based on the confirmed_by field before resolving the effective record.

## Concepts
- tag merging precedence
- confirmed_by provenance
- sticky deletions
- confidence threshold
- Python typing generics Mapping/Iterable

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 6 · Confidence: 1_
