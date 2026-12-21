---
type: FileRead
title: Read main orchestrator app.py for ImgTagPlus
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
resource: agentmemory://observation/obs_muqiwxbn_450c41a6e28e
tags: ["Python module architecture", "CLI orchestrator", "image tagging pipeline", "feedback persistence", "fileread"]
timestamp: 2026-10-02T05:29:30.032235+00:00
source: agentmemory
session_id: 20261002_002841_3b850e
importance: 4
confidence: 1
---
# Summary

Read the ImgTagPlus main orchestrator module app.py. It defines the core run() entry point for the CLI, feedback-aware scan refresh logic, and tagger dispatch. Understanding this file is essential for grasping how scanning, tagging, and metadata persistence are coordinated.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
- Module is the main orchestrator tying scanning, tagging, metadata writing, monitoring, and error handling into a single run() function called by the CLI
- Contains _refresh_scan_feedback() which honors persisted human feedback at scan time via read_tag_sidecar/write_tag_sidecar and apply_feedback_at_scan
- Contains _tag_with() which dispatches to tagger.tag_image with different arg patterns depending on whether the tagger supports precompute_tag_embeddings
- Imports from imgtagplus.converter, metadata, monitor, profiler, scanner, and tags submodules
- Uses standard library: argparse, logging, threading, time, datetime, pathlib, typing

## Concepts
- Python module architecture
- CLI orchestrator
- image tagging pipeline
- feedback persistence

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 4 · Confidence: 1_
