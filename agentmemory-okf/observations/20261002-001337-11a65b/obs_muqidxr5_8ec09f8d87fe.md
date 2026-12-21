---
type: FileRead
title: Read ImgTagPlus main orchestrator app.py
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
resource: agentmemory://observation/obs_muqidxr5_8ec09f8d87fe
tags: ["main orchestrator", "CLI entry point", "image tagging pipeline", "scan feedback persistence", "fileread"]
timestamp: 2026-10-02T05:14:44.126132+00:00
source: agentmemory
session_id: 20261002_001337_11a65b
importance: 3
confidence: 1
---
# Summary

Read the beginning of app.py, the central orchestrator module of the ImgTagPlus fork. It defines the run() CLI entry point and helper functions for applying human feedback at scan time and dispatching image tagging to the active tagger. The module integrates scanner, converter, metadata, monitor, profiler, and tags subsystems.

## Facts
- app.py is the main orchestrator for ImgTagPlus, tying together scanning, tagging, metadata writing, monitoring, and error handling into a single run() function called by the CLI
- Contains _refresh_scan_feedback() which honors persisted human feedback during scan time and never aborts a scan on failure
- Contains _tag_with() which dispatches to tagger based on precompute_tag_embeddings attribute (CLIP vs Florence-2 VLM handling)
- Imports from imgtagplus.scanner, converter, metadata, monitor, profiler, tags, and logger modules

## Concepts
- main orchestrator
- CLI entry point
- image tagging pipeline
- scan feedback persistence

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 3 · Confidence: 1_
