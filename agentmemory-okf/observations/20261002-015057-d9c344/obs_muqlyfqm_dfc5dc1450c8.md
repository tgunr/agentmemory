---
type: FileRead
title: Read app.py main orchestrator for ImgTagPlus
description: Initial portion showing imports and _refresh_scan_feedback function
resource: agentmemory://observation/obs_muqlyfqm_dfc5dc1450c8
tags: ["Python module orchestrator", "Image metadata sidecar management", "Human feedback loop in image tagging", "Taxonomy validation", "fileread"]
timestamp: 2026-10-02T06:54:39.401721+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 4
confidence: 1
---
# Summary

The agent read the beginning of app.py, the main orchestrator for ImgTagPlus. The visible code shows the import structure and the _refresh_scan_feedback function, which manages human feedback persistence during rescans to ensure user-confirmed and overridden tags survive while stale unvetted tags are purged. This matters because it reveals how the system prevents machine guesses from being promoted to user tags and handles taxonomy validation during feedback application.

## Facts
- Path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
- Module docstring: Main orchestrator tying scanning, tagging, metadata writing, monitoring, and error handling into run() called by CLI
- Key function _refresh_scan_feedback(image_path) honors persisted human feedback at scan time via XMP sidecar files
- Function purges stale unvetted tags, resolves feedback through apply_feedback_at_scan, and validates axis keys via validate_axis_key
- Imports modules: converter, metadata, monitor, profiler, scanner, tags, and internal logger

## Concepts
- Python module orchestrator
- Image metadata sidecar management
- Human feedback loop in image tagging
- Taxonomy validation

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 4 · Confidence: 1_
