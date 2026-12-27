---
type: FileRead
title: Read ImgTagPlus main orchestrator app.py
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
resource: agentmemory://observation/obs_muqjbe5j_fc773557cbc1
tags: ["Python application orchestrator", "Image tagging pipeline", "Feedback persistence at scan time", "CLI entry point", "fileread"]
timestamp: 2026-10-02T05:40:45.028748+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 5
confidence: 1
---
# Summary

Read the beginning of app.py, the main orchestrator for ImgTagPlus. This file defines the core run() pipeline and helper functions for scan-time feedback persistence and tagger invocation. Understanding it is essential for grasping how the CLI, scanner, taggers, and metadata writing are wired together.

## Facts
- File is the main orchestrator for ImgTagPlus, tying together scanning, tagging, metadata writing, monitoring, and error handling into a single run() function called by the CLI.
- Contains _refresh_scan_feedback() which honors persisted human feedback at scan time, resolving derived tags through the feedback artifact and persisting surviving axes as unvetted user tags.
- Contains _tag_with() which runs the active tagger against an image, branching behavior for CLIP (tags/threshold/max_tags) versus Florence-2 VLMs (max_tags only).
- Imports from imgtagplus.converter, metadata, monitor, profiler, scanner, and tags modules.
- File was read with limit 140 lines; output was truncated after line ~108.

## Concepts
- Python application orchestrator
- Image tagging pipeline
- Feedback persistence at scan time
- CLI entry point

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
