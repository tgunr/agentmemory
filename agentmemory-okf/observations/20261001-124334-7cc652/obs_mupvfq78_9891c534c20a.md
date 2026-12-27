---
type: FileRead
title: Read app.py main orchestrator
description: ImgTagPlus entry point with run() pipeline, error prompting, model resolution
resource: agentmemory://observation/obs_mupvfq78_9891c534c20a
tags: ["ImgTagPlus", "CLI orchestrator", "model resolution", "fileread"]
timestamp: 2026-10-01T18:32:16.481052+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

Read the top of ImgTagPlus's main orchestrator app.py. It wires together scanning, tagging, metadata writing, monitoring, and error handling into a single run() function. Model resolution supports internal keys or raw Hugging Face IDs with a clip default. Content was truncated after ~109 lines.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
- Defines _format_runtime(seconds) formatting elapsed time as HH:MM:SS
- Defines _prompt_on_error(message, timeout, silent, continue_on_error) interactive continuation prompt with timeout auto-continue
- run(args, progress_callback) returns exit code; sets up logging, resolves model_id against AVAILABLE_MODELS with fallback to raw HF id and default clip
- Imports: argparse, logging, threading, time, datetime, pathlib, imgtagplus.logger/metadata/monitor/profiler/scanner/tags

## Concepts
- ImgTagPlus
- CLI orchestrator
- model resolution

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
