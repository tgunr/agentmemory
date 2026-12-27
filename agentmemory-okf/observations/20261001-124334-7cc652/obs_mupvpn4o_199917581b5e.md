---
type: FileRead
title: Read ImgTagPlus main orchestrator app.py
description: First 160 lines of app.py showing pipeline entry, error handling, and model resolution
resource: agentmemory://observation/obs_mupvpn4o_199917581b5e
tags: ["ImgTagPlus", "Python CLI orchestrator", "image scanning", "XMP metadata writing", "file monitoring", "error handling", "timeout prompt", "threading", "fileread"]
timestamp: 2026-10-01T18:39:59.061552+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 3
confidence: 1
---
# Summary

The read returned the initial 160 lines of app.py, the main ImgTagPlus orchestrator. It documents the run() pipeline entry point, logging setup, runtime formatting, and a timed interactive error-continuation prompt, along with model resolution against AVAILABLE_MODELS. This establishes how CLI arguments flow into scanning, tagging, metadata writing, and monitoring.

## Facts
- app.py is the main orchestrator for ImgTagPlus and ties together scanning, tagging, metadata writing, monitoring, and error handling into a single run() function called by the CLI.
- run(args, progress_callback=None) executes the full tagging pipeline and returns an exit code; it calls log_setup.setup_logging with args.log_file and args.silent.
- _format_runtime converts elapsed seconds to HH:MM:SS using divmod and clamps negative values to zero.
- _prompt_on_error(message, timeout, silent, continue_on_error) returns whether processing should continue; it immediately continues when continue_on_error is set, aborts in silent mode, and otherwise shows an interactive Y/n prompt with a daemon input thread and timeout auto-continue.
- Imports include argparse, logging, threading, time, datetime, pathlib.Path, typing Callable and Optional, plus imgtagplus logger, metadata.write_xmp, monitor.Monitor, profiler.AVAILABLE_MODELS, scanner.scan, and tags.TAGS.
- Model resolution starts with args.model_id defaulting to clip, looks up AVAILABLE_MODELS, falls back to matching a full Hugging Face model ID by info id to an internal key, and has a default fallback when no model is found; the output was truncated before that fallback completed.

## Concepts
- ImgTagPlus
- Python CLI orchestrator
- image scanning
- XMP metadata writing
- file monitoring
- error handling
- timeout prompt
- threading
- model resolution
- Hugging Face model IDs

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 3 · Confidence: 1_
