---
type: FileRead
title: Read tags.py implementation details
description: Examining tag application and taxonomy logic
resource: agentmemory://observation/obs_muqho0bq_1befa131318a
tags: ["tagging taxonomy", "feedback application logic", "data merging", "validation error handling", "fileread"]
timestamp: 2026-10-02T04:54:34.403515+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 5
confidence: 1
---
# Summary

The user read a portion of `tags.py` to understand how user feedback is applied to image tags during the scanning process. This reveals the precedence logic where user interactions (confirmations, overrides, deletions) overwrite or supplement derived tags.

## Facts
- The `apply_feedback_at_scan` function merges user feedback (confirmed axes, deletions, overrides) with freshly derived tags.
- User-confirmed axes take precedence over derived tags.
- The `TaxonomyError` is caught during axis and value validation to prevent crashes during merge.
- The `taxonomy_summary` function provides a JSON-friendly structure of axes, labels, and values for the UI.

## Concepts
- tagging taxonomy
- feedback application logic
- data merging
- validation error handling

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
