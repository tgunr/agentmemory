---
type: Search
title: Grep reveals tag sidecar metadata structure in imgtagplus
description: Searched imgtagplus/metadata.py for function definitions and sidecar keys
resource: agentmemory://observation/obs_muqidfsg_5cba35dafa7c
tags: ["sidecar metadata", "user tag overrides", "feedback_for_future_scans", "write_tag_sidecar", "search"]
timestamp: 2026-10-02T05:14:20.846349+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

A grep command explored the metadata module to understand how user tag data persists. The results show a sidecar-based system where user_tags, user_deletions, user_overrides, and feedback_for_future_scans are structured fields managed by write_tag_sidecar, with each field defaulting to existing sidecar values when not explicitly provided.

## Facts
- Command ran in /Users/davec/Desktop/DXF/imgtagplus-fork
- Found write_xmp at line 43 and sidecar helper functions at lines 89-176
- Sidecar metadata keys listed at lines 208-211: user_tags, user_deletions, user_overrides, feedback_for_future_scans
- write_tag_sidecar defined at line 257 accepts user_tags, user_deletions, user_overrides parameters
- Lines 288-291 show these fields written to sidecar dict with fallback to existing values

## Concepts
- sidecar metadata
- user tag overrides
- feedback_for_future_scans
- write_tag_sidecar

## Files
- `imgtagplus/metadata.py`

_Importance: 5 · Confidence: 1_
