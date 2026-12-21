---
type: Search
title: Located merge_tags and apply_feedback_at_scan in tags.py
description: Searched imgtagplus/tags.py for function definitions
resource: agentmemory://observation/obs_muqo0exg_e9ee098006f6
tags: ["tag merging", "feedback application at scan time", "image classification precedence", "search"]
timestamp: 2026-10-02T07:52:10.898342+00:00
source: agentmemory
session_id: 20261002_023304_bccec3
importance: 5
confidence: 1
---
# Summary

A search for the patterns "def merge_tags|def apply_feedback_at_scan" located both function definitions in imgtagplus/tags.py. The results show merge_tags resolves effective classification per axis with user overrides taking precedence, while apply_feedback_at_scan applies persisted feedback artifacts to freshly derived tags at scan time without mutating derived_tags in place.

## Facts
- File searched: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
- merge_tags function defined at line 419 with parameters derived_tags, user_tags, user_overrides, user_deletions
- apply_feedback_at_scan function defined at line 602 with parameters feedback, derived_tags
- merge_tags precedence per axis: user_tags with confirmed_by "user" wins highest
- apply_feedback_at_scan docstring states deletion suppresses re-emitted derived tag, override replaces it, user-confirmed axis wins outright

## Concepts
- tag merging
- feedback application at scan time
- image classification precedence

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
