---
type: FileRead
title: Inspect imgtagplus/tags.py implementation
description: Examining feedback application logic and USER_CONFIRMED_BY constants
resource: agentmemory://observation/obs_muqjiofi_ac6ab5099215
tags: ["feedback loop", "tagging provenance", "data merging", "user_confirmed_by", "fileread"]
timestamp: 2026-10-02T05:46:24.939862+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 5
confidence: 1
---
# Summary

The user inspected the core tag processing logic in imgtagplus/tags.py. This reveals how user-provided feedback (confirmations/overrides) is merged with system-derived tags during a scan.

## Facts
- USER_CONFIRMED_BY is a tuple containing ("user", "taxonomy_owner", "unvetted")
- apply_feedback_at_scan implements logic to merge persisted feedback (confirmed, deleted, or overridden axes) with fresh derived tags
- The feedback artifact includes user_confirmed_axes, user_deleted_axes, user_overrides, and applied_at_utc
- DERIVED_CONFIDENCE_THRESHOLD is set to 0.25

## Concepts
- feedback loop
- tagging provenance
- data merging
- user_confirmed_by

## Files
- `imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
