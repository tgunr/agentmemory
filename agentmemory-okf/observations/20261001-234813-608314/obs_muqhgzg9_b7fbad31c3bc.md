---
type: FileRead
title: Read merge_tags function in tags.py
description: Offset 370, limit 100 lines showing tag resolution logic
resource: agentmemory://observation/obs_muqhgzg9_b7fbad31c3bc
tags: ["tag merging and precedence resolution", "image classification", "Python", "fileread"]
timestamp: 2026-10-02T04:49:06.677600+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 5
confidence: 1
---
# Summary

Read lines 370-461+ of tags.py showing the merge_tags function which implements precedence-based tag resolution for image classification. The function combines derived tags, user tags, user overrides, and user deletions, with user-confirmed tags taking highest priority and derived tags suppressed below a confidence threshold.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
- Function merge_tags resolves effective classification for one image using four axes of precedence
- Precedence: user_tags (confirmed_by: "user") > user_overrides > user_tags (unvetted/taxonomy_owner) > derived_tags
- user_deletions are sticky — deleted axes are not re-emitted from derived tags
- Returns {} when nothing survives; no UNCATEGORIZED placeholder is synthesized
- Depends on AXES, normalize_key, label_for, and DERIVED_CONFIDENCE_THRESHOLD

## Concepts
- tag merging and precedence resolution
- image classification
- Python

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
