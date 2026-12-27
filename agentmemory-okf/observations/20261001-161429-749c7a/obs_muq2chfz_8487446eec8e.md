---
type: FileRead
title: Read feedback serialization and scan-time application logic in tags.py
description: Lines 505-588+ of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
resource: agentmemory://observation/obs_muq2chfz_8487446eec8e
tags: ["feedback artifact", "axis override", "tag deletion", "taxonomy validation", "merge_tags", "fileread"]
timestamp: 2026-10-01T21:45:42.474278+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 4
confidence: 1
---
# Summary

The agent read a section of tags.py containing feedback persistence and application logic. The first visible function serializes user axis confirmations, deletions, and overrides into a JSON-serializable artifact with an optional hash pattern. The second function, apply_feedback_at_scan, applies that artifact at scan time to freshly derived tags without mutating them, delegating to merge_tags.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
- Lines 505-540 construct a feedback artifact dict with user_confirmed_axes, user_deleted_axes, user_overrides, applied_at_utc, and optional similar_file_hash_pattern
- Lines 543-588+ define apply_feedback_at_scan, which applies persisted feedback to derived tags without mutating them in place
- Feedback semantics: deletions suppress re-emitted tags, overrides replace them, user-confirmed axes win outright
- Validation uses validate_axis_key and validate_value_key, catching TaxonomyError to skip invalid entries
- Final result is produced by merge_tags combining derived_tags, user_tags, and user_overrides

## Concepts
- feedback artifact
- axis override
- tag deletion
- taxonomy validation
- merge_tags

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 4 · Confidence: 1_
