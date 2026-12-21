---
type: FileRead
title: Read merge_tags function in tags.py
description: Lines 419-503 of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
resource: agentmemory://observation/obs_muqo0h3n_14e7eb0b2fe1
tags: ["tag merge precedence", "image classification resolution", "derived tags vs user tags", "fileread"]
timestamp: 2026-10-02T07:52:13.712274+00:00
source: agentmemory
session_id: 20261002_023304_bccec3
importance: 5
confidence: 1
---
# Summary

Read the merge_tags function which implements tag precedence resolution for image classification. The function combines derived, user-confirmed, user-override, and user-unvetted tags per axis, respecting sticky deletions. This is core business logic for determining effective image tags.

## Facts
- Function merge_tags resolves effective classification for one image
- Precedence: user_tags confirmed_by "user" > user_overrides > user_tags confirmed_by "unvetted"/"taxonomy_owner" > derived_tags
- user_deletions are sticky — deleted axes are not re-emitted from derived tags
- Returns {} when nothing survives; no UNCATEGORIZED placeholder is synthesized
- Code normalizes keys via normalize_key and looks up labels via label_for(key)
- File has 682 total lines; read was truncated at line 503 (offset 419)

## Concepts
- tag merge precedence
- image classification resolution
- derived tags vs user tags

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
