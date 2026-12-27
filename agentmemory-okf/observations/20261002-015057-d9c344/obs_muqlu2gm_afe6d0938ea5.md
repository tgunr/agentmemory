---
type: FileRead
title: Read ImgTagPlus main orchestrator app.py
description: Project: /Users/davec/Desktop/DXF/imgtagplus-fork
resource: agentmemory://observation/obs_muqlu2gm_afe6d0938ea5
tags: ["Python application orchestrator", "image tagging feedback loop", "XMP sidecar metadata", "human-in-the-loop tag validation", "fileread"]
timestamp: 2026-10-02T06:51:15.570533+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 3
confidence: 1
---
# Summary

Read the main orchestrator module app.py of the ImgTagPlus project. The file defines _refresh_scan_feedback, which reconciles stored human feedback with scan results by re-asserting confirmed and overridden axes while purging stale unvetted tags left by an earlier bug. This matters because it governs how human tag corrections persist across rescans without clobbering fresh analyzer output.

## Facts
- File read: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
- app.py is the main orchestrator tying scanning, tagging, metadata writing, monitoring, and error handling into a single run() function called by CLI
- Contains _refresh_scan_feedback(image_path) function that honors persisted human feedback at scan time
- Function purges stale user_tags with confirmed_by == "unvetted" left over from a pre-fix stamper bug
- Re-asserts user_confirmed axes as confirmed_by: "user" and user_override axes as override records from feedback_for_future_scans
- Pure derived axes are skipped to avoid promoting machine guesses into user_tags; user_unvetted records are dropped
- Failures in _refresh_scan_feedback never abort a scan; XMP sidecar remains the primary artifact
- Imports modules: logger, converter, metadata, monitor, profiler, scanner, tags

## Concepts
- Python application orchestrator
- image tagging feedback loop
- XMP sidecar metadata
- human-in-the-loop tag validation

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 3 · Confidence: 1_
