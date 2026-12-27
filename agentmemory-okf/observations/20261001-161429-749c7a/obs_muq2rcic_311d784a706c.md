---
type: FileRead
title: Read feedback artifact functions in tags.py
description: Lines 486-573 of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
resource: agentmemory://observation/obs_muq2rcic_311d784a706c
tags: ["feedback_for_future_scans artifact", "scan-time tag application", "user confirmation/override/deletion", "imgtagplus", "fileread"]
timestamp: 2026-10-01T21:57:15.919550+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 5
confidence: 1
---
# Summary

Read the core feedback loop implementation in imgtagplus/tags.py. build_feedback_artifact captures what a human actually did during tag review (confirmed axes, deletions, overrides) and serializes it for future scans. apply_feedback_at_scan is the scan-time consumer that merges persisted feedback back into derived tags. This is central to the human-in-the-loop tag correction workflow.

## Facts
- build_feedback_artifact constructs the feedback_for_future_scans artifact with user_confirmed_axes, user_deleted_axes, and user_overrides
- Axes with no human input are omitted entirely; artifact returns {} when there is no human input at all
- apply_feedback_at_scan applies persisted feedback to freshly derived tags at scan time without mutating derived_tags in place
- Scan-time semantics: deletion suppresses the tag, override replaces it, user-confirmed axis wins outright
- Functions reference AXES, normalize_key, hash_prefix_pattern, _utc_now_iso, validate_axis_key, validate_value_key, label_for, merge_tags, and TaxonomyError

## Concepts
- feedback_for_future_scans artifact
- scan-time tag application
- user confirmation/override/deletion
- imgtagplus

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
