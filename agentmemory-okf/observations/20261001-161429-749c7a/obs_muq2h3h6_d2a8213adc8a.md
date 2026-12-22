---
type: FileRead
title: Read tags.py axis resolution and feedback artifact logic
description: imgtagplus-fork/imgtagplus/tags.py lines 444-531
resource: agentmemory://observation/obs_muq2h3h6_d2a8213adc8a
tags: ["axis resolution priority", "DERIVED_CONFIDENCE_THRESHOLD", "feedback_for_future_scans artifact", "user_confirmed_axes", "fileread"]
timestamp: 2026-10-01T21:49:17.655328+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 5
confidence: 1
---
# Summary

Read lines 444-531 of tags.py, revealing the axis resolution priority (unvetted user overrides derived records meeting a confidence threshold) and the feedback artifact builder that persists only explicit human actions—confirmed axes, deletions, and overrides—returning an empty dict when no human input exists.

## Facts
- Lines 444-454: unvetted user input takes precedence for an axis when a key exists, source set to "user_unvetted"
- Lines 456-469: derived records apply when key exists and confidence >= DERIVED_CONFIDENCE_THRESHOLD, source set to "derived"
- hash_prefix_pattern() normalizes a file hash, strips underscores, and returns a "{prefix}*" glob pattern
- build_feedback_artifact() builds feedback_for_future_scans recording only user_confirmed_axes, user_deleted_axes, and user_overrides
- Confirmed axes require record.get("confirmed_by") == "user"; artifact returns {} if no human input

## Concepts
- axis resolution priority
- DERIVED_CONFIDENCE_THRESHOLD
- feedback_for_future_scans artifact
- user_confirmed_axes

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
