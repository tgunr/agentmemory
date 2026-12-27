---
type: FileRead
title: Read feedback persistence logic in imgtagplus app.py
description: Lines 128-206 of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
resource: agentmemory://observation/obs_murag7pn_9f458ea8e394
tags: ["taxonomy tag feedback loop", "XMP sidecar persistence", "user_confirmed / user_override / derived tag sources", "stale unvetted tag purging", "fileread"]
timestamp: 2026-10-02T18:20:19.591093+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 4
confidence: 1
---
# Summary

Read lines 128-206 of app.py showing how human feedback is applied to taxonomy tags and how _refresh_scan_feedback re-evaluates stored sidecar data at scan time. The code distinguishes between human-confirmed/overridden axes and pure analyzer-derived axes, purging stale unvetted leftovers while ensuring failures never interrupt scanning. This is core to the feedback-loop persistence mechanism for image tagging.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
- write_tag_sidecar persists derived_tags, file_hash, and output_dir for an image_path
- Function _refresh_scan_feedback honors persisted human feedback at scan time
- Feedback sources handled: user_confirmed, user_override, derived, user_unvetted
- Stale user_unvetted tags (confirmed_by == "unvetted") are purged from user_tags
- apply_feedback_at_scan resolves feedback against derived tags
- validate_axis_key and TaxonomyError validate axis keys during feedback resolution
- Exceptions in feedback refresh are caught and logged without aborting a scan

## Concepts
- taxonomy tag feedback loop
- XMP sidecar persistence
- user_confirmed / user_override / derived tag sources
- stale unvetted tag purging

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 4 · Confidence: 1_
