---
type: CommandRun
title: Inspected merge_tags implementation in tags.py
description: grep -n "def merge_tags" -A 95 imgtagplus/tags.py | head -110
resource: agentmemory://observation/obs_muqjduwg_42346c66e6f5
tags: ["tag merge precedence", "derived_tags vs user_tags vs user_overrides vs user_deletions", "DERIVED_CONFIDENCE_THRESHOLD", "imgtagplus", "commandrun"]
timestamp: 2026-10-02T05:42:40.045753+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 5
confidence: 1
---
# Summary

Inspected the merge_tags function which resolves effective image tag classification. It implements a four-tier precedence system combining user-confirmed tags, user overrides, unvetted user tags, and ML-derived tags, with sticky user deletions and no UNCATEGORIZED fallback. This is core business logic for how image classifications are resolved in imgtagplus.

## Facts
- Function merge_tags defined at line 419 in /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
- Signature: merge_tags(derived_tags, user_tags, user_overrides, user_deletions) -> dict[str, dict[str, Any]]
- Precedence per axis (highest wins): user_tags confirmed_by "user" > user_overrides > user_tags unvetted/taxonomy_owner > derived_tags above DERIVED_CONFIDENCE_THRESHOLD
- user_deletions are sticky: deleted axes are dropped and NOT re-emitted from derived tags
- Returns {} when nothing survives; contract forbids synthesizing an UNCATEGORIZED placeholder
- Iterates over AXES; for each axis checks confirmed_user, override_record, unvetted_user, then derived_record
- Derived tags require confidence >= DERIVED_CONFIDENCE_THRESHOLD to be included

## Concepts
- tag merge precedence
- derived_tags vs user_tags vs user_overrides vs user_deletions
- DERIVED_CONFIDENCE_THRESHOLD
- imgtagplus

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
