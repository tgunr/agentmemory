---
type: FileRead
title: Read ImgTagPlus main orchestrator app.py
description: First 109 visible lines of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
resource: agentmemory://observation/obs_mupukce5_40de2be1daf5
tags: ["CLI orchestrator pattern", "interactive error handling with timeout", "Hugging Face model ID resolution", "fileread"]
timestamp: 2026-10-01T18:07:52.248335+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 4
confidence: 1
---
# Summary

Read the first 180 lines (output truncated at line 109) of app.py, revealing the run() entry point, error-prompting logic with timeout, runtime formatting helper, and model resolution from internal keys or Hugging Face IDs.

## Facts
- File is the main orchestrator tying scanning, tagging, metadata writing, monitoring, and error handling into a single run() function called by the CLI
- Defines _format_runtime() to format elapsed seconds as HH:MM:SS
- Defines _prompt_on_error() with interactive timeout-based auto-continue, honoring silent and continue_on_error flags
- run() accepts argparse.Namespace and optional progress_callback, returns exit code int
- Model ID resolution supports internal keys or raw Hugging Face IDs, falling back to clip if not found
- Imports from imgtagplus.logger, metadata, monitor, profiler, scanner, and tags modules

## Concepts
- CLI orchestrator pattern
- interactive error handling with timeout
- Hugging Face model ID resolution

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 4 · Confidence: 1_
