---
type: CommandRun
title: Read first 120 lines of imgtagplus/app.py
description: sed -n '1,120p' imgtagplus/app.py in /Users/davec/Desktop/DXF/imgtagplus-fork
resource: agentmemory://observation/obs_muqigx78_081f55492eec
tags: ["Python module orchestrator", "CLI run entry point", "feedback-persisted scanning", "CLIP Florence-2 tagger dispatch", "XMP sidecar metadata", "commandrun"]
timestamp: 2026-10-02T05:17:03.378266+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 4
confidence: 1
---
# Summary

The agent read the first 120 lines of imgtagplus/app.py, revealing the main orchestrator module. It shows how run() coordinates scanning and tagging, how human feedback is persisted across scans via XMP sidecars (_refresh_scan_feedback), and how different taggers (CLIP vs Florence-2) are dispatched (_tag_with). This establishes the core control flow for the ImgTagPlus image tagging pipeline.

## Facts
- Command: sed -n '1,120p' imgtagplus/app.py
- Workdir: /Users/davec/Desktop/DXF/imgtagplus-fork
- app.py is the main orchestrator for ImgTagPlus, tying together scanning, tagging, metadata writing, monitoring, and error handling into a single run() function called by the CLI
- Contains _refresh_scan_feedback() which honors persisted human feedback at scan time, preventing deleted axes from resurrecting and confirmed/overridden axes from being clobbered by fresh analyzer guesses
- Contains _tag_with() dispatching between CLIP (tags/threshold/max_tags) and Florence-2 VLMs (max_tags only) taggers
- Contains _format_runtime() for HH:MM:SS elapsed time formatting
- Imports from imgtagplus.converter, .metadata, .monitor, .profiler, .scanner, and .tags modules

## Concepts
- Python module orchestrator
- CLI run entry point
- feedback-persisted scanning
- CLIP Florence-2 tagger dispatch
- XMP sidecar metadata

## Files
- `imgtagplus/app.py`

_Importance: 4 · Confidence: 1_
