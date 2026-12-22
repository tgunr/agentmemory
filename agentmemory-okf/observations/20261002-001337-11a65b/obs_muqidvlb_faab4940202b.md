---
type: Search
title: Searched codebase for tag state and feedback functions
description: Searched Python files in imgtagplus package for scan feedback and sidecar management
resource: agentmemory://observation/obs_muqidvlb_faab4940202b
tags: ["scan feedback", "sidecar file", "XMP metadata", "threading lock", "image tagging", "search"]
timestamp: 2026-10-02T05:14:41.325018+00:00
source: agentmemory
session_id: 20261002_001337_11a65b
importance: 4
confidence: 1
---
# Summary

A codebase search was performed across Python files in the imgtagplus package to locate functions managing tag state, scan feedback, sidecar writing, and image locking. The results confirm that app.py orchestrates _refresh_scan_feedback and write_tag_sidecar during image processing, while metadata.py defines _get_image_lock and documents the feedback_for_future_scans sidecar artifact. The search returned 138 matches but was truncated, indicating additional matches exist in other files.

## Facts
- Tool: search_files, pattern matched _save_tag_state|_refresh_scan_feedback|apply_feedback_at_scan|write_tag_sidecar|_get_image_lock|merge_sidecar|feedback_for_future_scans
- Matched files: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py and /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py
- app.py contains _refresh_scan_feedback at line 45 and write_tag_sidecar usage around line 85
- metadata.py defines _get_image_lock at line 176 and lists feedback_for_future_scans at line 211
- Sidecar file (.imgtagplus.json) carries derived_tags, user tags, deletions, overrides, and feedback_for_future_scans artifact
- JSON sidecar is deliberately separate from XMP file so DAM software never sees internal bookkeeping
- Search results truncated, total_count_is_lower_bound true, 138 matches found

## Concepts
- scan feedback
- sidecar file
- XMP metadata
- threading lock
- image tagging

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 4 · Confidence: 1_
