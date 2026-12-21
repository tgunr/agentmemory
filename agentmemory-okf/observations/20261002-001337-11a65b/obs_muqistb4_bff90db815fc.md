---
type: FileRead
title: Read tags.py feedback artifact and scan-application functions
description: Read tags.py starting at line 546 with limit 110; tool output was truncated.
resource: agentmemory://observation/obs_muqistb4_bff90db815fc
tags: ["feedback artifact", "tag taxonomy", "scan-time feedback application", "hash prefix pattern", "Python type hints", "fileread"]
timestamp: 2026-10-02T05:26:18.205414+00:00
source: agentmemory
session_id: 20261002_001337_11a65b
importance: 2
confidence: 1
---
# Summary

The read covered the feedback-artifact builder and the scan-time application logic in tags.py. These functions encode human-only feedback so future scans can suppress, replace, or honor axis decisions without mutating derived tags; the observed output was truncated before the remainder of apply_feedback_at_scan.

## Facts
- Read /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py starting at line 546 with limit 110; observed content is truncated inside apply_feedback_at_scan while building user_overrides.
- build_feedback_artifact is keyword-only and accepts file_hash, user_tags, user_deletions, user_overrides, and applied_at_utc, returning a dict artifact for feedback_for_future_scans.
- The artifact records only human actions: user_confirmed_axes for AXES entries whose record has confirmed_by equal to user, user_deleted_axes from normalized deletion axes, and user_overrides containing old, new, and reason per axis.
- Axes without human input are omitted, and if there are no confirmed axes, deletions, or overrides the function returns an empty dict.
- When present, the artifact includes applied_at_utc defaulting to _utc_now_iso and optionally similar_file_hash_pattern from hash_prefix_pattern(file_hash).
- apply_feedback_at_scan takes a feedback mapping and derived_tags mapping and returns merged tags; empty or non-mapping feedback falls back to merge_tags(derived_tags=derived_tags).
- Confirmed feedback axes are validated with validate_axis_key and validate_value_key, TaxonomyError entries are skipped, and valid entries become user tag objects with key, label, and confirmed_by set to user.
- The docstring states scan-time behavior: deletion suppresses re-emitted derived tags, overrides replace them, and user-confirmed axes win outright; derived_tags are never mutated in place.

## Concepts
- feedback artifact
- tag taxonomy
- scan-time feedback application
- hash prefix pattern
- Python type hints

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 2 · Confidence: 1_
