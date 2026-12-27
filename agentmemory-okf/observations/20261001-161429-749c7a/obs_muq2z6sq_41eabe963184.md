---
type: FileRead
title: Read merge_tags function in tags.py
description: imgtagplus-fork/tags.py lines 379-424
resource: agentmemory://observation/obs_muq2z6sq_41eabe963184
tags: ["tag merging precedence", "image classification", "fileread"]
timestamp: 2026-10-01T22:03:21.766231+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 5
confidence: 1
---
# Summary

Read the beginning of the merge_tags function in tags.py, which implements a four-tier precedence system for resolving image classification tags. The function handles user-confirmed tags, user overrides, unvetted user tags, and derived tags, with sticky deletions that prevent re-emission from derived sources. Output was truncated at line 424, indicating more logic follows.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py, 623 lines, 27168 bytes
- Read lines 379-424 (46 lines starting at offset 379), output truncated
- merge_tags resolves effective classification for one image with per-axis precedence
- Precedence: user_tags confirmed_by "user" > user_overrides > user_tags unvetted/taxonomy_owner > derived_tags
- user_deletions are sticky — deleted axes are not re-emitted from derived tags
- Returns {} when nothing survives; no UNCATEGORIZED placeholder synthesized
- Uses AXES constant, normalize_key function, DERIVED_CONFIDENCE_THRESHOLD
- Hint: continue reading at offset=425

## Concepts
- tag merging precedence
- image classification

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
