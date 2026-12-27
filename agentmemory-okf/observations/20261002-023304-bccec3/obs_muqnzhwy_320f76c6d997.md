---
type: Search
title: Search for sidecar and feedback functions in app.py
description: Searched pattern derived_tags|apply_feedback_at_scan|sidecar|tag_sidecar|write_tag_sidecar in imgtagplus/app.py
resource: agentmemory://observation/obs_muqnzhwy_320f76c6d997
tags: ["sidecar file handling", "tag feedback system", "XMP sidecar", "tag_sidecar", "search"]
timestamp: 2026-10-02T07:51:28.112307+00:00
source: agentmemory
session_id: 20261002_023304_bccec3
importance: 4
confidence: 1
---
# Summary

A file search was performed in imgtagplus/app.py for sidecar and feedback-related patterns. The results show code that reads XMP sidecar tags, purges unvetted user-tag leftovers, applies feedback to derived tags via apply_feedback_at_scan, validates axis keys, and persists changes by writing the tag sidecar. The output was truncated after line 135 with 104 total matches reported.

## Facts
- File searched: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
- Pattern: derived_tags|apply_feedback_at_scan|sidecar|tag_sidecar|write_tag_sidecar
- Total matches: 104 (lower bound, output truncated)
- Visible matched lines in app.py: 62-135
- Functions identified: read_tag_sidecar, apply_feedback_at_scan, write_tag_sidecar
- Logic: purges stale unvetted user tags, applies feedback to derived tags, validates axis keys, writes updated sidecar

## Concepts
- sidecar file handling
- tag feedback system
- XMP sidecar
- tag_sidecar

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 4 · Confidence: 1_
