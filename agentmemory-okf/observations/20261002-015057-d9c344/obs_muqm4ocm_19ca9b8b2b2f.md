---
type: Search
title: Search for apply_feedback_at_scan in tags_view.py
description: Locating feedback application logic during scan time
resource: agentmemory://observation/obs_muqm4ocm_19ca9b8b2b2f
tags: ["feedback application logic", "tag reconciliation", "scan-time processing", "search"]
timestamp: 2026-10-02T06:59:30.500312+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 5
confidence: 1
---
# Summary

I searched for the definition of `apply_feedback_at_scan` to understand how user feedback is applied to tags during the scanning process. The implementation shows a logic where user confirmations, deletions, and overrides are reconciled with derived tags.

## Facts
- The function `apply_feedback_at_scan` is located in `/tmp/tags_view.py` at line 602.
- The function applies persisted feedback (confirmations, deletions, overrides) to freshly derived tags.
- Deletions suppress re-emitted tags, overrides replace them, and user-confirmed axes take precedence.
- The function signature accepts `feedback` and `derived_tags` as Mappings.

## Concepts
- feedback application logic
- tag reconciliation
- scan-time processing

## Files
- `/tmp/tags_view.py`

_Importance: 5 · Confidence: 1_
