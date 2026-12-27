---
type: FileRead
title: Read feedback artifact functions in tags.py
description: Lines 483-570 of imgtagplus/tags.py showing build_feedback_artifact and apply_feedback_at_scan
resource: agentmemory://observation/obs_muq1jg5v_d020bcc712b7
tags: ["feedback artifact", "scan-time tag application", "user_confirmed_axes", "user_deleted_axes", "user_overrides", "fileread"]
timestamp: 2026-10-01T21:23:07.791360+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 4
confidence: 1
---
# Summary

Read lines 483-570 of tags.py, revealing the build_feedback_artifact function that constructs a feedback artifact capturing only human actions (confirmed axes, deletions, overrides) and the apply_feedback_at_scan function that applies this feedback at scan time without mutating derived tags in place.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
- build_feedback_artifact constructs a feedback_for_future_scans dict with user_confirmed_axes, user_deleted_axes, user_overrides, and applied_at_utc
- Artifact returns empty {} when no human input exists, allowing callers to skip writing it
- apply_feedback_at_scan applies persisted feedback to derived tags at scan time: deletions suppress, overrides replace, confirmed axes win outright
- derived_tags are never mutated in place by apply_feedback_at_scan
- hash_prefix_pattern(file_hash) adds similar_file_hash_pattern to the artifact when a pattern exists

## Concepts
- feedback artifact
- scan-time tag application
- user_confirmed_axes
- user_deleted_axes
- user_overrides

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 4 · Confidence: 1_
