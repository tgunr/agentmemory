---
type: FileRead
title: Read ImgTagPlus main orchestrator app.py
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
resource: agentmemory://observation/obs_mupymomo_39ab3f990069
tags: ["Python CLI orchestrator", "image tagging pipeline", "error handling with timeout", "fileread"]
timestamp: 2026-10-01T20:01:39.884984+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 5
confidence: 1
---
# Summary

Read the main orchestrator file for ImgTagPlus. It defines the run() entry point used by the CLI, helper functions for tagging dispatch (_tag_with), runtime formatting (_format_runtime), and interactive error handling (_prompt_on_error). The file imports across the imgtagplus package, confirming app.py is the central wiring module for the image tagging pipeline.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
- Module docstring: Main orchestrator tying scanning, tagging, metadata writing, monitoring, and error handling into run() called by CLI
- run(args, progress_callback) executes the full tagging pipeline and returns int exit code
- _tag_with dispatches tagger.tag_image with tags/threshold/max_tags for CLIP-like taggers, or just max_tags for Florence-2 VLMs
- _prompt_on_error handles interactive error continuation with timeout auto-continue; respects --continue-on-error and silent modes
- Imports from imgtagplus submodules: converter, metadata, monitor, profiler, scanner, tags, logger

## Concepts
- Python CLI orchestrator
- image tagging pipeline
- error handling with timeout

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
