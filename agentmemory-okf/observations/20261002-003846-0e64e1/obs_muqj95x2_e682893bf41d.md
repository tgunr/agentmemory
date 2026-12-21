---
type: FileRead
title: Read ImgTagPlus main orchestrator app.py
description: Main entry point tying scanning, tagging, metadata, and monitoring together
resource: agentmemory://observation/obs_muqj95x2_e682893bf41d
tags: ["CLI orchestrator", "sidecar feedback persistence", "image tagging pipeline", "fileread"]
timestamp: 2026-10-02T05:39:01.042867+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 2
confidence: 1
---
# Summary

Read the beginning of app.py, the main orchestrator for ImgTagPlus. The file contains helper functions for refreshing scan feedback from sidecars and tagging images with active taggers, and imports across the imgtagplus package.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
- Defines run() function called by CLI to orchestrate scanning, tagging, metadata writing, monitoring, and error handling
- Contains _refresh_scan_feedback() to honor persisted human feedback during rescan without clobbering confirmed axes
- Contains _tag_with() to run taggers (CLIP, Florence-2 VLMs) against images with run settings
- Imports from imgtagplus.converter, metadata, monitor, profiler, scanner, and tags modules

## Concepts
- CLI orchestrator
- sidecar feedback persistence
- image tagging pipeline

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 2 · Confidence: 1_
