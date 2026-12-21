---
type: Search
title: Search for sidecar and feedback functions in app.py
description: post_tool_call hook after search_files for derived_tags, apply_feedback_at_scan, sidecar patterns
resource: agentmemory://observation/obs_muqnzff9_d0494ce2d44b
tags: ["tag sidecar read/write", "apply_feedback_at_scan", "derived_tags persistence", "human feedback override at scan time", "search"]
timestamp: 2026-10-02T07:51:24.883396+00:00
source: agentmemory
session_id: 20261002_023304_bccec3
importance: 5
confidence: 1
---
# Summary

A search_files call searched app.py for sidecar and feedback-related patterns. It found imports of read_tag_sidecar/write_tag_sidecar from metadata and apply_feedback_at_scan from tags. The function at line 47 honors persisted human feedback during rescan by reading the sidecar and filtering out stale unvetted tags while preserving confirmed/overridden axes. Results were truncated, indicating more matches exist beyond offset 40.

## Facts
- Tool: search_files, context=4, limit=40, output_mode=content
- Pattern: derived_tags|apply_feedback_at_scan|sidecar|tag_sidecar|write_tag_sidecar
- File searched: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
- Imports from imgtagplus.metadata: compute_file_hash, read_tag_sidecar, write_tag_sidecar, write_xmp
- Import from imgtagplus.tags: TAGS, TaxonomyError, apply_feedback_at_scan, make_override, validate_axis_key
- Function apply_feedback_at_scan defined at line 47, handles persisted human feedback at scan time
- Line 67: reads tag sidecar via read_tag_sidecar(image_path)
- Logic: re-asserts user_confirmed as confirmed_by:"user", re-asserts user_override, skips pure derived axes, drops user_unvetted records
- Total matches: 84 (lower bound), results truncated at 40 offset

## Concepts
- tag sidecar read/write
- apply_feedback_at_scan
- derived_tags persistence
- human feedback override at scan time

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
