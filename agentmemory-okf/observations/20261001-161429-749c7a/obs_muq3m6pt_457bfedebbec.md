---
type: FileRead
title: Read tags.py feedback artifact functions
description: Lines 486+ of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
resource: agentmemory://observation/obs_muq3m6pt_457bfedebbec
tags: ["feedback artifact", "scan-time tag application", "human-in-the-loop tags", "TaxonomyError validation", "fileread"]
timestamp: 2026-10-01T22:21:14.749700+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 6
confidence: 1
---
# Summary

Read the feedback subsystem in tags.py. build_feedback_artifact captures only human actions (confirmations, deletions, overrides) and returns {} when none exist. apply_feedback_at_scan is the scan-time half that re-applies persisted feedback without mutating derived_tags, with validation guarding against bad persisted data.

## Facts
- build_feedback_artifact(file_hash, user_tags, user_deletions, user_overrides, applied_at_utc) builds the feedback_for_future_scans artifact
- Only records human actions: user_confirmed_axes (axes where confirmed_by == "user"), user_deleted_axes (sorted normalized keys), user_overrides (axis → {old, new, reason})
- Axes with no human input are omitted; empty result is {} so callers can skip writing
- Artifact includes applied_at_utc (defaults to _utc_now_iso()) and similar_file_hash_pattern when hash_prefix_pattern(file_hash) returns a pattern
- apply_feedback_at_scan(feedback, derived_tags) applies persisted feedback to freshly derived tags; deletions suppress, overrides replace, user-confirmed wins outright
- derived_tags are never mutated in place; invalid axes/keys are skipped via TaxonomyError handling
- user_tags reconstructed from confirmed_axes with confirmed_by="user", validated via validate_axis_key/validate_value_key

## Concepts
- feedback artifact
- scan-time tag application
- human-in-the-loop tags
- TaxonomyError validation

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 6 · Confidence: 1_
