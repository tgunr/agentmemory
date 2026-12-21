---
type: FileRead
title: Read tags.py feedback persistence and scan-time application
description: Python module for constructing and applying human tag feedback artifacts
resource: agentmemory://observation/obs_muq1v2y4_b86c3ec56469
tags: ["Python feedback artifact", "tag normalization", "taxonomy validation", "scan-time merge", "hash prefix pattern", "fileread"]
timestamp: 2026-10-01T21:32:10.536590+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 2
confidence: 1
---
# Summary

This read documents how imgtagplus persists human tag corrections and reapplies them during later scans. It shows the normalization and validation path that keeps confirmed, deleted, and overridden axes separate from freshly derived tags.

## Facts
- Read /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py from line 499 onward with a limit of 130 lines, covering feedback artifact construction and scan-time application.
- The feedback builder copies user_tags and user_overrides into dicts, normalizes deletions with normalize_key into a sorted set, and omits axes with no human input; if there are no confirmed axes, deletions, or overrides it returns an empty dict.
- Confirmed axes are included only when a user record has confirmed_by equal to user and a non-empty normalized key; overrides are normalized for old, new, and reason.
- The artifact contains user_confirmed_axes, user_deleted_axes, user_overrides, and applied_at_utc defaulting to current UTC ISO time, plus similar_file_hash_pattern when hash_prefix_pattern(file_hash) is truthy.
- apply_feedback_at_scan applies persisted feedback to freshly derived tags at scan time, with deletions suppressing re-emitted derived tags, overrides replacing them, and user-confirmed axes winning outright; derived_tags are not mutated in place.
- Missing or empty feedback returns merge_tags(derived_tags=derived_tags); confirmed and override entries are validated with validate_axis_key and validate_value_key, and invalid entries that raise TaxonomyError are skipped.

## Concepts
- Python feedback artifact
- tag normalization
- taxonomy validation
- scan-time merge
- hash prefix pattern

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 2 · Confidence: 1_
