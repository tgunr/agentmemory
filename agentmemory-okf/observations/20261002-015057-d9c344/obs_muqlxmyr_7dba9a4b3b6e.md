---
type: FileRead
title: Read feedback artifact logic in tags.py
description: Lines 561-645 of imgtagplus/tags.py showing user feedback serialization and scan-time application
resource: agentmemory://observation/obs_muqlxmyr_7dba9a4b3b6e
tags: ["user feedback artifact", "tag override and deletion", "scan-time tag merging", "taxonomy validation", "fileread"]
timestamp: 2026-10-02T06:54:02.105723+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 5
confidence: 1
---
# Summary

Read the tail of a function that serializes user tag feedback into an artifact dict, followed by apply_feedback_at_scan which merges that artifact back into derived tags at scan time. This defines the contract for persisting and re-applying human corrections to auto-derived image tags.

## Facts
- File read: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py, lines 561 onward
- Artifact dict contains user_confirmed_axes, user_deleted_axes, user_overrides, applied_at_utc, and optional similar_file_hash_pattern
- Empty artifact ({}) returned when no confirmed axes, deletions, or overrides exist
- apply_feedback_at_scan applies persisted feedback to derived tags: deletion suppresses, override replaces, confirmed axis wins outright
- derived_tags are never mutated in place by apply_feedback_at_scan
- Invalid axes/keys in feedback are skipped via TaxonomyError handling

## Concepts
- user feedback artifact
- tag override and deletion
- scan-time tag merging
- taxonomy validation

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
