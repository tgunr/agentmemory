---
type: FileRead
title: Read tag merge logic in tags.py
description: Lines 400-499 of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
resource: agentmemory://observation/obs_muqnj7zd_687aced40daf
tags: ["tag merge precedence", "user deletions sticky", "Python dict merging", "fileread"]
timestamp: 2026-10-02T07:38:48.742287+00:00
source: agentmemory
session_id: 20261002_023304_bccec3
importance: 4
confidence: 1
---
# Summary

Read the core tag-resolution logic in tags.py, including the _deletion_axis helper and the merge_tags function that implements precedence rules for derived, user-confirmed, user-overridden, and unvetted tags, with sticky user deletions.

## Facts
- Function _deletion_axis(entry) returns the canonical lowercase axis name from a user_deletions entry, accepting either a bare axis string or a {"axis", "key", "set_at_utc"} record; unrecognised entries return None.
- Function merge_tags(derived_tags, user_tags, user_overrides, user_deletions) resolves the effective classification for one image with per-axis precedence: user confirmed_by "user" > user_overrides > user confirmed_by "unvetted"/"taxonomy_owner" > derived_tags.
- Axes listed in user_deletions are dropped from the result and are NOT re-emitted from derived tags — human deletions are sticky.
- merge_tags returns {} when nothing survives; the contract forbids synthesizing an UNCATEGORIZED placeholder.

## Concepts
- tag merge precedence
- user deletions sticky
- Python dict merging

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 4 · Confidence: 1_
