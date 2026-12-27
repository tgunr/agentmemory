---
type: CommandRun
title: Inspected imgtagplus tag merging and feedback artifact logic
description: Python inspect of imgtagplus.tags in the imgtagplus-fork virtualenv
resource: agentmemory://observation/obs_muq3fo3x_c92946ec7248
tags: ["Python inspect", "tag merging", "provenance tracking", "confidence threshold", "feedback artifact", "user overrides and deletions", "commandrun"]
timestamp: 2026-10-01T22:16:10.697778+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 5
confidence: 1
---
# Summary

The agent inspected the tag-merge and feedback-artifact implementation to understand provenance and precedence before changing behavior. The findings clarify how confirmed, overridden, unvetted, and derived tag records are represented and how human feedback is serialized for future scans.

## Facts
- Ran a Python inspection script with the repo virtualenv at /Users/davec/Desktop/DXF/imgtagplus-fork/.venv/bin/python to inspect imgtagplus.tags.
- merge_tags builds per-axis effective records containing key, label from label_for(key), source, confirmed_by where applicable, and confidence for derived records.
- Observed effective record sources: user_confirmed with confirmed_by user; user_override; user_unvetted preserving the unvetted record confirmed_by; and derived only when a key exists and confidence is at or above DERIVED_CONFIDENCE_THRESHOLD.
- build_feedback_artifact is keyword-only with required file_hash and optional user_tags, user_deletions, user_overrides, and applied_at_utc; it returns a dict.
- build_feedback_artifact documents that it records only human input: user_confirmed_axes for confirmed_by user, user_deleted_axes for deleted axes, and user_overrides as axis to old/new/reason; axes without human input are omitted and never zero-filled, and no human input returns an empty dict so callers can skip writing it.
- apply_feedback_at_scan accepts feedback and derived_tags mappings and returns a mapping from axis to axis record dictionaries.
- make_override takes axis, old, new, optional reason, and optional set_at_utc; make_user_tag takes axis, key, confirmed_by defaulting to user, and optional set_at_utc; validate_axis_key returns a string axis key.
- The printed build_feedback_artifact body was truncated after artifact initialization, so later artifact field construction was not visible.

## Concepts
- Python inspect
- tag merging
- provenance tracking
- confidence threshold
- feedback artifact
- user overrides and deletions

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork`

_Importance: 5 · Confidence: 1_
