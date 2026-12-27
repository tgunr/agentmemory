---
type: FileRead
title: Read ImgTagPlus main orchestrator app.py
description: Main pipeline tying scanning, tagging, metadata, monitoring, error handling
resource: agentmemory://observation/obs_mupzbrwe_0274e229c55d
tags: ["ImgTagPlus pipeline orchestrator", "CLIP vs VLM tagger dispatch", "error prompt with timeout", "fileread"]
timestamp: 2026-10-01T20:21:10.521949+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 5
confidence: 1
---
# Summary

Read the ImgTagPlus orchestrator module. It exposes run() as the CLI entry point and helper functions for tagging dispatch, runtime formatting, and interactive error prompting. The run() body was truncated in the observation.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
- Imports submodules: converter (DEFAULT_RASTER_PX, VECTOR_EXTENSIONS, rasterize_vector, errors), metadata.write_xmp, monitor.Monitor, profiler.AVAILABLE_MODELS, scanner.scan, tags.TAGS
- _tag_with dispatches by tagger capability: CLIP-style taggers get tags=TAGS, threshold, max_tags; VLMs (Florence-2) get only max_tags
- _format_runtime formats elapsed seconds as HH:MM:SS
- _prompt_on_error returns bool: continue_on_error/silent short-circuit; otherwise interactive prompt with timeout auto-continue
- run(args, progress_callback) is the single entry point called by CLI; content was truncated mid-definition

## Concepts
- ImgTagPlus pipeline orchestrator
- CLIP vs VLM tagger dispatch
- error prompt with timeout

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
