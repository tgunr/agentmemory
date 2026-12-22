---
type: FileRead
title: Read ImgTagPlus main orchestrator app.py
description: Reviewed the core run() coordinator and _refresh_scan_feedback logic
resource: agentmemory://observation/obs_muqnc9l0_ed56e992a788
tags: ["Python orchestrator", "XMP sidecar metadata", "human feedback loop", "image tagging", "fileread"]
timestamp: 2026-10-02T07:33:24.225231+00:00
source: agentmemory
session_id: 20261002_023304_bccec3
importance: 3
confidence: 1
---
# Summary

Read the ImgTagPlus orchestrator to understand how scanning, tagging, and metadata writing are coordinated. The file's key logic is _refresh_scan_feedback, which safely re-applies human-confirmed and overridden tags from sidecars during rescans without resurrecting deleted axes or clobbering confirmed axes with fresh analyzer guesses.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
- app.py is the main orchestrator tying scanning, tagging, metadata writing, monitoring, and error handling into a single run() function called by the CLI
- Imports from imgtagplus.converter, metadata, monitor, profiler, scanner, and tags modules
- Contains _refresh_scan_feedback(image_path) which honors persisted human feedback at scan time, purging stale unvetted tags and re-asserting user_confirmed/user_override axes while skipping pure derived axes
- Feedback is read from XMP sidecar via read_tag_sidecar; failures never abort a scan since the sidecar is the primary artifact

## Concepts
- Python orchestrator
- XMP sidecar metadata
- human feedback loop
- image tagging

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 3 · Confidence: 1_
