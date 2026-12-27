---
type: FileRead
title: Read merge_tags function in tags.py
description: Lines 379+ of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
resource: agentmemory://observation/obs_muq1ust9_3e96d0dd08c7
tags: ["tag merging", "classification precedence", "image tagging", "imgtagplus", "fileread"]
timestamp: 2026-10-01T21:31:57.388967+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 5
confidence: 1
---
# Summary

Read the merge_tags function which implements the tag resolution precedence logic for image classification. It combines user-confirmed tags, user overrides, unvetted user tags, and ML-derived tags into an effective classification dict, respecting sticky user deletions. This is core business logic for the imgtagplus fork.

## Facts
- Function merge_tags resolves effective classification for one image
- Precedence: user_tags confirmed_by "user" > user_overrides > user_tags unvetted/taxonomy_owner > derived_tags above DERIVED_CONFIDENCE_THRESHOLD
- user_deletions are sticky — deleted axes are not re-emitted from derived tags
- Returns {} when nothing survives; no UNCATEGORIZED placeholder is synthesized
- Uses helpers AXES, normalize_key, label_for, and constant DERIVED_CONFIDENCE_THRESHOLD
- Output was truncated around line 467

## Concepts
- tag merging
- classification precedence
- image tagging
- imgtagplus

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
