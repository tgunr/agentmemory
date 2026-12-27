---
type: FileRead
title: Read tags_view.py deletion/override/merge helpers
description: /tmp/tags_view.py lines 342–418 (truncated)
resource: agentmemory://observation/obs_muqm049l_ae435cc328fa
tags: ["taxonomy merge", "user override", "sticky deletion", "confirmed_by precedence", "fileread"]
timestamp: 2026-10-02T06:55:57.844859+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 5
confidence: 1
---
# Summary

Read a portion of /tmp/tags_view.py exposing taxonomy record builders and merge logic. Deletions are sticky, overrides validate new values, and merge_tags enforces a four-tier precedence while forbidding UNCATEGORIZED placeholders.

## Facts
- make_deletion(axis, key=None, *, set_at_utc=None) builds a deletion record with canonical_axis, old_key, set_at_utc; key optional for axes deleted before any value existed.
- make_override(axis, old, new, *, reason="", set_at_utc=None) builds a user-override record; new must be a legal axis value, old may be None.
- _deletion_axis(entry) returns canonical lowercase axis from either a bare string or {"axis","key","set_at_utc"} record; returns None for unrecognized entries.
- merge_tags(derived_tags, user_tags, user_overrides, user_deletions) resolves effective classification with precedence: confirmed user_tags > user_overrides > unvetted/user tags > derived tags.
- Any axis in user_deletions is dropped and not re-emitted from derived tags (sticky human deletion); returns {} when nothing survives.

## Concepts
- taxonomy merge
- user override
- sticky deletion
- confirmed_by precedence

## Files
- `/tmp/tags_view.py`

_Importance: 5 · Confidence: 1_
