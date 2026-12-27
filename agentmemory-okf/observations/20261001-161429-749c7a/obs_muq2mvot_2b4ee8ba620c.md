---
type: FileRead
title: Read feedback artifact functions in tags.py
description: Lines 487-572 of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
resource: agentmemory://observation/obs_muq2mvot_2b4ee8ba620c
tags: ["feedback artifact", "scan-time tag merging", "user overrides and deletions", "tag confirmation workflow", "fileread"]
timestamp: 2026-10-01T21:53:47.498412+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 5
confidence: 1
---
# Summary

Read the implementation of two feedback-related functions in tags.py. build_feedback_artifact constructs a serializable artifact capturing only human actions (confirmations, deletions, overrides) for future scans. apply_feedback_at_scan is the scan-time counterpart that merges persisted feedback with freshly derived tags, suppressing deleted tags, applying overrides, and letting user-confirmed axes win outright.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
- Function build_feedback_artifact builds feedback_for_future_scans artifact recording user_confirmed_axes, user_deleted_axes, user_overrides, and applied_at_utc
- Function apply_feedback_at_scan applies persisted feedback to derived tags at scan time, handling deletions, overrides, and user-confirmed axes without mutating derived_tags in place
- build_feedback_artifact returns {} when no human input exists; callers can skip writing empty artifacts
- apply_feedback_at_scan validates axis keys and value keys via validate_axis_key and validate_value_key, skipping entries that raise TaxonomyError

## Concepts
- feedback artifact
- scan-time tag merging
- user overrides and deletions
- tag confirmation workflow

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
