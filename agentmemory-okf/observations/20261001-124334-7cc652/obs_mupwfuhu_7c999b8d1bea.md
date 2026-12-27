---
type: FileRead
title: Read main orchestrator app.py in ImgTagPlus
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
resource: agentmemory://observation/obs_mupwfuhu_7c999b8d1bea
tags: ["Python CLI orchestrator", "Error handling with interactive timeout", "ImgTagPlus", "fileread"]
timestamp: 2026-10-01T19:00:21.660925+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 3
confidence: 1
---
# Summary

Read the main orchestrator file for ImgTagPlus, which contains the run() entry point called by the CLI, error prompting logic with timeout, and model resolution logic supporting both internal keys and Hugging Face model IDs.

## Facts
- File is the main orchestrator tying together scanning, tagging, metadata writing, monitoring, and error handling into a single run() function
- Contains _format_runtime() for HH:MM:SS formatting and _prompt_on_error() with interactive timeout prompt, silent mode, and continue_on_error support
- Imports from imgtagplus: logger, write_xmp, Monitor, AVAILABLE_MODELS, scan, TAGS
- run() resolves model ID supporting internal keys or raw Hugging Face IDs, with fallback to clip
- Content truncated around line 108 during logging setup phase

## Concepts
- Python CLI orchestrator
- Error handling with interactive timeout
- ImgTagPlus

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 3 · Confidence: 1_
