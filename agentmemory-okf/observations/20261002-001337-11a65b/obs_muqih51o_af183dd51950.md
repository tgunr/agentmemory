---
type: FileRead
title: Read app.py source code
description: Inspecting core logic in imgtagplus/app.py
resource: agentmemory://observation/obs_muqih51o_af183dd51950
tags: ["XMP sidecar files", "tagging feedback loop", "taxonomy validation", "VLM tagging", "fileread"]
timestamp: 2026-10-02T05:17:13.545085+00:00
source: agentmemory
session_id: 20261002_001337_11a65b
importance: 5
confidence: 1
---
# Summary

The user read a segment of the main application logic to understand how the system handles tag feedback and scanning. The code reveals a mechanism for reconciling previously derived tags with user-provided feedback via sidecar files.

## Facts
- Function _refresh_scan_feedback implements logic to honor human feedback during rescans.
- Feedback is stored in an XMP sidecar file.
- Resolved tags from feedback are persisted as "unvetted" user tags to avoid clobbering confirmed human input.
- Function _tag_with handles different tagger argument requirements (e.g., CLIP vs Florence-2).

## Concepts
- XMP sidecar files
- tagging feedback loop
- taxonomy validation
- VLM tagging

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
