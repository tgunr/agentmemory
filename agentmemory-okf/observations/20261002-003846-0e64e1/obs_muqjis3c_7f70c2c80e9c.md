---
type: FileRead
title: Examine merge_tags function logic
description: grep search for tag merging precedence in imgtagplus/tags.py
resource: agentmemory://observation/obs_muqjis3c_7f70c2c80e9c
tags: ["tag precedence", "data merging logic", "classification resolution", "sticky deletions", "fileread"]
timestamp: 2026-10-02T05:46:29.685678+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 6
confidence: 1
---
# Summary

The user inspected the implementation of `merge_tags` to understand how different tag sources (user, override, unvetted, derived) are prioritized. This reveals the business logic for resolving classification conflicts and handling deletions.

## Facts
- The `merge_tags` function implements a precedence hierarchy for resolving image classifications.
- Precedence order (highest to lowest): 1. user_tags (confirmed_by: "user"), 2. user_overrides, 3. user_tags (unvetted/taxonomy_owner), 4. derived_tags.
- Human deletions via `user_deletions` are "sticky" and override all other tag sources for a given axis.
- The function uses `normalize_key` and `label_for` to process keys.

## Concepts
- tag precedence
- data merging logic
- classification resolution
- sticky deletions

## Files
- `imgtagplus/tags.py`

_Importance: 6 · Confidence: 1_
