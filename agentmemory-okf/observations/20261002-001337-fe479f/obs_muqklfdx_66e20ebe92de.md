---
type: CommandRun
title: Inspected feedback artifact functions in tags.py
description: Grep in /Users/davec/Desktop/DXF/imgtagplus-fork for imgtagplus/tags.py feedback logic
resource: agentmemory://observation/obs_muqklfdx_66e20ebe92de
tags: ["feedback artifact", "scan-time tag merging", "taxonomy validation", "user overrides and deletions", "Python type hints", "commandrun"]
timestamp: 2026-10-02T06:16:32.803477+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

A grep in the DXF imgtagplus-fork repository inspected two functions in tags.py that define feedback persistence and scan-time application. The code shows a human-only feedback artifact contract with confirmed, deleted, and overridden axes, validated before merging into derived tags. The output was truncated before the end of build_feedback_artifact.

## Facts
- Command searched /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py for apply_feedback_at_scan and build_feedback_artifact.
- apply_feedback_at_scan starts at line 602 and accepts feedback plus derived_tags mappings, returning merged tags; its docstring says it is the scan-time half of the contract where deletion suppresses a re-emitted derived tag, override replaces it, and a user-confirmed axis wins outright.
- The function does not mutate derived_tags in place; empty or non-mapping feedback returns merge_tags with derived_tags.
- It reads user_confirmed_axes, user_deleted_axes, and user_overrides, validates axis and value keys, and skips invalid TaxonomyError entries.
- Confirmed axes become user tags with confirmed_by set to user; overrides keep normalized old or None, canonical new, and a string reason.
- build_feedback_artifact starts at line 546 and builds the feedback_for_future_scans artifact from only human actions: confirmed axes, deleted axes, and overrides.
- Axes without human input are omitted rather than zero-filled, and an artifact with no human input is an empty dict so callers can skip writing it.
- Deletions are sorted and unique via _deletion_axis; confirmed_axes is built by iterating AXES and including records with confirmed_by equal to user and a non-empty normalized key; override_axes includes mappings with normalized old, new, and reason fields.
- The captured output was truncated after line 586 of build_feedback_artifact, so its final return or merge behavior was not observed.

## Concepts
- feedback artifact
- scan-time tag merging
- taxonomy validation
- user overrides and deletions
- Python type hints

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
