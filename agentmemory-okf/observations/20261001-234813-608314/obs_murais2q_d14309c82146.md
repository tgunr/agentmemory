---
type: FileRead
title: Read merge_tags function in tags.py
description: Lines 596-640 of imgtagplus/tags.py showing tag precedence logic
resource: agentmemory://observation/obs_murais2q_d14309c82146
tags: ["tag precedence", "merge_tags", "image classification", "sticky deletions", "fileread"]
timestamp: 2026-10-02T18:22:19.294198+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 3
confidence: 1
---
# Summary

Read the beginning of the merge_tags function in tags.py, which implements the effective tag classification resolution for one image. The function applies a four-level precedence system across axes, where user-confirmed tags win over overrides, which win over unvetted user tags, which win over derived tags; human deletions are sticky and suppress derived re-emission. Output was truncated at line 640 of 928.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
- Lines read: 596-640 (offset 596, limit 45); total file is 928 lines, 41313 bytes
- Function merge_tags takes derived_tags, user_tags, user_overrides, user_deletions and returns dict[str, dict[str, Any]]
- Precedence per axis: 1. user_tags confirmed_by "user", 2. user_overrides, 3. user_tags unvetted/taxonomy_owner, 4. derived_tags below DERIVED_CONFIDENCE_THRESHOLD
- user_deletions are sticky — deleted axes are dropped and not re-emitted from derived tags
- Returns {} when nothing survives; contract forbids synthesizing an UNCATEGORIZED placeholder
- Output truncated at line 640; hint suggests offset=641 to continue reading

## Concepts
- tag precedence
- merge_tags
- image classification
- sticky deletions

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 3 · Confidence: 1_
