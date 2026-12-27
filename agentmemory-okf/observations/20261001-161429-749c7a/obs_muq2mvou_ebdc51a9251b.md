---
type: FileRead
title: Read tag merge logic in tags.py
description: lines 326-424+ of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
resource: agentmemory://observation/obs_muq2mvou_ebdc51a9251b
tags: ["tag merge precedence", "user overrides", "confirmed_by validation", "fileread"]
timestamp: 2026-10-01T21:53:47.498219+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 5
confidence: 1
---
# Summary

Read the core tag-resolution module showing how user assertions, overrides, and derived classifications are merged per image axis. The code enforces a strict precedence hierarchy and treats human deletions as irreversible, which is central to the tagging system's correctness contract.

## Facts
- make_user_tag(axis, key, *, confirmed_by="user", set_at_utc=None) builds a validated user-tag record; confirmed_by must be in USER_CONFIRMED_BY and the record must NOT carry confidence
- make_override(axis, old, new, *, reason="", set_at_utc=None) builds a user-override record validating new via validate_value_key and normalizing old via normalize_key
- merge_tags(derived_tags, user_tags, user_overrides, user_deletions) resolves effective classification per axis with precedence: user (confirmed_by="user") > user_overrides > unvetted/taxonomy_owner tags > derived_tags below DERIVED_CONFIDENCE_THRESHOLD
- user_deletions are sticky: deleted axes are dropped and NOT re-emitted from derived tags; returns {} when nothing survives and forbids synthesizing an UNCATEGORIZED placeholder

## Concepts
- tag merge precedence
- user overrides
- confirmed_by validation

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
