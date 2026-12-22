---
type: FileRead
title: Read merge_tags function in tags.py
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py lines 379-443
resource: agentmemory://observation/obs_muq2gzbz_952b8091a3d6
tags: ["tag precedence resolution", "image classification", "merge_tags", "sticky deletions", "fileread"]
timestamp: 2026-10-01T21:49:12.283837+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 5
confidence: 1
---
# Summary

Read the merge_tags function from tags.py, which resolves effective image classification by merging derived tags with user tags, overrides, and deletions according to a defined precedence hierarchy. The function implements sticky human deletions (deleted axes never reappear from derived tags) and forbids synthesizing an UNCATEGORIZED placeholder. Output was truncated at line 443 of 623, requiring a continued read at offset 444.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py, 623 total lines, 27168 bytes
- Function merge_tags(derived_tags, user_tags, user_overrides, user_deletions) -> dict[str, dict[str, Any]]
- Precedence: user_tags confirmed_by="user" > user_overrides > user_tags confirmed_by="unvetted"/"taxonomy_owner" > derived_tags (suppressed below DERIVED_CONFIDENCE_THRESHOLD)
- user_deletions are sticky — deleted axes are not re-emitted from derived tags
- Returns {} when nothing survives; no UNCATEGORIZED placeholder synthesized
- Read truncated at line 443; hint: use offset=444 to continue
- Timestamp: 2026-10-01T21:49:12.283837+00:00

## Concepts
- tag precedence resolution
- image classification
- merge_tags
- sticky deletions

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
