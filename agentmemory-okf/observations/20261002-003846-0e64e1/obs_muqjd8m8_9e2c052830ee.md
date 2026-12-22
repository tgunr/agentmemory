---
type: FileRead
title: Read main orchestrator app.py for ImgTagPlus
description: Post-tool-call observation of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
resource: agentmemory://observation/obs_muqjd8m8_9e2c052830ee
tags: ["Python CLI orchestrator", "image tagging workflow", "XMP sidecar metadata", "human feedback persistence in scans", "CLIP / Florence-2 tagger dispatch", "fileread"]
timestamp: 2026-10-02T05:42:11.165330+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 5
confidence: 1
---
# Summary

Read the beginning of app.py, the main orchestrator for ImgTagPlus. It coordinates the image tagging pipeline and contains _refresh_scan_feedback for persisting human feedback across rescans and _tag_with for selecting between CLIP and Florence-2 tagging backends. This establishes the core CLI entry point and module dependencies for the project.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
- app.py is the main orchestrator tying scanning, tagging, metadata writing, monitoring, and error handling into a run() function called by the CLI
- Imports from imgtagplus.converter, metadata, monitor, profiler, scanner, and tags modules
- Defines _refresh_scan_feedback() to honor persisted human feedback during rescans without resurrecting deleted axes or clobbering confirmed tags
- Defines _tag_with() to dispatch tagging between CLIP (tags/threshold) and Florence-2 VLMs based on tagger capabilities
- Uses argparse and module-level logger named log

## Concepts
- Python CLI orchestrator
- image tagging workflow
- XMP sidecar metadata
- human feedback persistence in scans
- CLIP / Florence-2 tagger dispatch

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
