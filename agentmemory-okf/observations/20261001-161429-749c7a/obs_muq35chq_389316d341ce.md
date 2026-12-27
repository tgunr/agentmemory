---
type: FileRead
title: Inspect apply_feedback_at_scan and build_feedback_artifact in imgtagplus.tags
description: Retrieved source via inspect.getsource in /Users/davec/Desktop/DXF/imgtagplus-fork
resource: agentmemory://observation/obs_muq35chq_389316d341ce
tags: ["feedback artifact contract", "scan-time tag merging", "taxonomy validation", "fileread"]
timestamp: 2026-10-01T22:08:09.081797+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 6
confidence: 1
---
# Summary

Read two core functions implementing the scan-time feedback contract: apply_feedback_at_scan merges persisted feedback onto freshly derived tags without mutating inputs, and build_feedback_artifact constructs a minimal human-input-only feedback artifact. The retrieved source was truncated, so file_hash and applied_at_utc handling remain unseen.

## Facts
- apply_feedback_at_scan(feedback, derived_tags) returns merged tags; suppresses re-emitted derived tags on deletion, replaces on override, user-confirmed axis wins outright; derived_tags never mutated in place.
- Feedback artifact fields consumed: user_confirmed_axes, user_deleted_axes (as deleted_axes), user_overrides.
- Confirmed axes require TaxonomyError-safe validation via validate_axis_key/validate_value_key; invalid entries skipped.
- Overrides record old/new/reason keys, with old normalized or None.
- build_feedback_artifact records only human input: user_confirmed_axes (axes where confirmed_by == "user"), user_deleted_axes (sorted unique normalized), user_overrides (old/new/reason).
- Axes with no human input omitted; artifact with no human input returns {}.
- Output truncated before full build_feedback_artifact body (file_hash/applied_at_utc handling not shown).

## Concepts
- feedback artifact contract
- scan-time tag merging
- taxonomy validation

## Files
- `imgtagplus/tags.py`

_Importance: 6 · Confidence: 1_
