---
type: Search
title: Search for sidecar writing and scan feedback functions
description: Grep and line inspection in imgtagplus/app.py
resource: agentmemory://observation/obs_muqjjfpk_ecf668e3c704
tags: ["sidecar file writing", "scan feedback loop", "XMP metadata", "error handling loop", "search"]
timestamp: 2026-10-02T05:47:00.294449+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 4
confidence: 1
---
# Summary

The user searched for specific function names in imgtagplus/app.py to understand how sidecar files are written and how the scan feedback loop is refreshed. The code snippet shows that after writing an XMP file, the system calls _refresh_scan_feedback to update the application state.

## Facts
- Found definition of _refresh_scan_feedback at line 45
- Found usage of write_tag_sidecar at line 85 and line 29
- The function _refresh_scan_feedback(img_path) is called after write_xmp to update UI/state
- Processing logic includes error handling with _prompt_on_error for user interaction

## Concepts
- sidecar file writing
- scan feedback loop
- XMP metadata
- error handling loop

## Files
- `imgtagplus/app.py`

_Importance: 4 · Confidence: 1_
