---
type: FileRead
title: Read tags.py implementation
description: Examining tag merging logic and precedence rules
resource: agentmemory://observation/obs_muqnrwtk_ce2ca95b0d92
tags: ["tag precedence logic", "data merging", "classification resolution", "sticky deletions", "fileread"]
timestamp: 2026-10-02T07:45:34.180981+00:00
source: agentmemory
session_id: 20261002_023304_bccec3
importance: 5
confidence: 1
---
# Summary

The user read a portion of `tags.py` to understand how different tag sources (derived, user, overrides, deletions) are merged and prioritized. This is crucial for understanding the classification resolution engine.

## Facts
- The `merge_tags` function resolves effective classifications based on a specific hierarchy.
- Precedence order: 1. user_tags (confirmed_by: "user"), 2. user_overrides, 3. user_tags (confirmed_by: "unvetted"/"taxonomy_owner"), 4. derived_tags.
- `user_deletions` are "sticky" and prevent an axis from being re-emitted even if derived tags exist.
- `_deletion_axis` handles both raw strings and mapping records for deletions.

## Concepts
- tag precedence logic
- data merging
- classification resolution
- sticky deletions

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
