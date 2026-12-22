---
type: FileRead
title: Read merge_tags logic in tags.py
description: Read lines 401-492+ of imgtagplus/tags.py showing deletion axis normalization and tag merge precedence
resource: agentmemory://observation/obs_muqngxuo_87c4694f7502
tags: ["tag merge precedence", "user_deletions sticky deletion", "derived_tags vs user_tags classification", "fileread"]
timestamp: 2026-10-02T07:37:02.301200+00:00
source: agentmemory
session_id: 20261002_023304_bccec3
importance: 4
confidence: 1
---
# Summary

Read the merge_tags implementation and _deletion_axis helper from tags.py to understand how user overrides, confirmed tags, unvetted tags, derived tags, and deletions are resolved into effective per-axis classifications.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
- _deletion_axis accepts bare axis string or {"axis", "key", "set_at_utc"} record; returns canonical lowercase axis or None
- merge_tags precedence: user_tags confirmed_by "user" > user_overrides > user_tags unvetted/taxonomy_owner > derived_tags
- user_deletions are sticky: deleted axes are dropped and not re-emitted from derived tags
- merge_tags returns {} when nothing survives; no UNCATEGORIZED placeholder is synthesized

## Concepts
- tag merge precedence
- user_deletions sticky deletion
- derived_tags vs user_tags classification

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 4 · Confidence: 1_
