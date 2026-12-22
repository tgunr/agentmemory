---
type: FileRead
title: Read tag CRUD test file (lines 330-370)
description: /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_tag_crud.py
resource: agentmemory://observation/obs_muqj9l8i_5e904c46abf9
tags: ["apply_feedback_at_scan", "derived tags", "axis deletion persistence", "merge_sidecar", "fileread"]
timestamp: 2026-10-02T05:39:20.895167+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 4
confidence: 1
---
# Summary

Read the tail of test_tag_crud.py covering feedback application, derived tag passthrough, axis deletion persistence across rescans, and merge_sidecar shape compatibility. The tests confirm human deletions win over re-derived tags and that feedback can override or drop derived tag keys.

## Facts
- Lines 337-340: apply_feedback_at_scan lets user feedback override derived geometry_kind to OPEN_CONTOUR and remove material_family
- Lines 343-345: empty feedback passes derived tags through unchanged
- Lines 348-365: deleting an axis persists through rescan; re-derived tags do not resurrect deleted axes
- Lines 368-370: merge_sidecar output shape matches API user tag setting for axes
- File has 370 total lines, 14166 bytes, read was not truncated

## Concepts
- apply_feedback_at_scan
- derived tags
- axis deletion persistence
- merge_sidecar

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_tag_crud.py`

_Importance: 4 · Confidence: 1_
