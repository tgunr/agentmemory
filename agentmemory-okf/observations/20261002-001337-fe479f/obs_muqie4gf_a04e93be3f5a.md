---
type: FileRead
title: Read feedback artifact functions in tags.py
description: Lines 533-619 of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
resource: agentmemory://observation/obs_muqie4gf_a04e93be3f5a
tags: ["feedback artifact", "hash prefix pattern", "scan-time tag application", "imgtagplus", "fileread"]
timestamp: 2026-10-02T05:14:52.813002+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

Read lines 533-619 of tags.py, revealing the feedback persistence and application layer: hash_prefix_pattern generates glob-style hash buckets, build_feedback_artifact serializes user confirmations/deletions/overrides into a scan artifact, and apply_feedback_at_scan merges that artifact back onto freshly derived tags without mutating inputs.

## Facts
- hash_prefix_pattern normalizes a file hash, removes underscores, and returns prefix + "*" glob pattern for bucketing similar files
- build_feedback_artifact constructs the feedback_for_future_scans dict with user_confirmed_axes, user_deleted_axes, user_overrides, applied_at_utc, and optional similar_file_hash_pattern; returns {} when no human input exists
- apply_feedback_at_scan applies a persisted feedback artifact to derived tags at scan time: deletions suppress tags, overrides replace them, user-confirmed axes win outright, and derived_tags are never mutated in place
- The feedback artifact only records axes with human input and never zero-fills absent axes

## Concepts
- feedback artifact
- hash prefix pattern
- scan-time tag application
- imgtagplus

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
