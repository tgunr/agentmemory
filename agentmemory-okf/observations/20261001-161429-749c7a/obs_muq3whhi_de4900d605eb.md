---
type: FileRead
title: Read feedback artifact functions in tags.py
description: Lines 474+ of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
resource: agentmemory://observation/obs_muq3whhi_de4900d605eb
tags: ["feedback artifact", "hash prefix pattern", "scan-time feedback application", "user overrides deletions confirmations", "fileread"]
timestamp: 2026-10-01T22:29:15.262601+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 5
confidence: 1
---
# Summary

Read the tail of tags.py showing the feedback system: hash prefix bucketing, artifact construction from user actions (confirm/delete/override), and scan-time application logic that merges feedback with derived tags without mutation. This is the core contract for persisting and re-applying human tag corrections across scans.

## Facts
- hash_prefix_pattern(file_hash, length=FEEDBACK_HASH_PREFIX_LEN) returns a glob-ish prefix pattern like "{prefix}*" after normalizing and stripping underscores
- build_feedback_artifact constructs the feedback_for_future_scans dict with user_confirmed_axes, user_deleted_axes, user_overrides, applied_at_utc, and optional similar_file_hash_pattern
- build_feedback_artifact returns {} when there is no human input at all, allowing callers to skip writing it
- apply_feedback_at_scan applies persisted feedback at scan time: deletions suppress derived tags, overrides replace them, user-confirmed axes win outright, and derived_tags are never mutated in place
- Confirmed axes only include records where confirmed_by == "user"; deletions are normalized and sorted

## Concepts
- feedback artifact
- hash prefix pattern
- scan-time feedback application
- user overrides deletions confirmations

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
