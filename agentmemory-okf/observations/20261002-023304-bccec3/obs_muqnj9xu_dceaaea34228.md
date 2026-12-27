---
type: FileRead
title: Read ImgTagPlus main orchestrator app.py
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
resource: agentmemory://observation/obs_muqnj9xu_dceaaea34228
tags: ["Python module orchestrator", "Image tagging feedback loop", "XMP sidecar metadata", "Tag taxonomy validation", "fileread"]
timestamp: 2026-10-02T07:38:51.279363+00:00
source: agentmemory
session_id: 20261002_023304_bccec3
importance: 3
confidence: 1
---
# Summary

Read the ImgTagPlus main orchestrator module app.py. The file defines the CLI entry point and a _refresh_scan_feedback() function that safely reapplies human-confirmed and overridden tag axes from XMP sidecar feedback artifacts during rescans, while purging stale unvetted tags from an earlier bug. This matters because it governs how human tag corrections persist across scans without being clobbered by fresh analyzer guesses.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
- Module is the main orchestrator tying scanning, tagging, metadata writing, monitoring, and error handling into a single run() function called by the CLI
- Contains _refresh_scan_feedback() which reconciles persisted human feedback with scan results without aborting on failures
- Function purges stale user tags with confirmed_by: "unvetted" left by a previous buggy stamper so they don't outrank fresh analyzer output forever
- Re-asserts user_confirmed as confirmed_by: "user" tags and user_override records from the feedback_for_future_scans artifact
- Pure derived axes are skipped to avoid promoting machine guesses into user_tags
- Imports from imgtagplus.converter, imgtagplus.metadata, imgtagplus.monitor, imgtagplus.profiler, imgtagplus.scanner, and imgtagplus.tags

## Concepts
- Python module orchestrator
- Image tagging feedback loop
- XMP sidecar metadata
- Tag taxonomy validation

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 3 · Confidence: 1_
