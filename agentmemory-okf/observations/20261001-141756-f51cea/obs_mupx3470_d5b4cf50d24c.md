---
type: FileRead
title: Read imgtagplus/app.py main orchestrator
description: Core pipeline tying scanning, tagging, metadata writing, monitoring, error handling
resource: agentmemory://observation/obs_mupx3470_d5b4cf50d24c
tags: ["CLI orchestrator", "model resolution", "error handling prompt", "fileread"]
timestamp: 2026-10-01T19:18:27.321154+00:00
source: agentmemory
session_id: 20261001_141756_f51cea
importance: 6
confidence: 1
---
# Summary

Read the main orchestrator module of ImgTagPlus. It defines runtime formatting and interactive error-prompt helpers, plus the run() pipeline entry point that resolves model info and initializes logging and timing.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/app.py
- run(args, progress_callback) is the main entry point returning an exit code
- Imports: argparse, logging, threading, time, datetime, pathlib, Callable/Optional; imgtagplus.logger, metadata.write_xmp, monitor.Monitor, profiler.AVAILABLE_MODELS, scanner.scan, tags.TAGS
- Helper _format_runtime(seconds) returns HH:MM:SS formatted elapsed time
- Helper _prompt_on_error(message, timeout, silent, continue_on_error) returns bool; supports --continue-on-error, silent abort, and interactive timed prompt (auto-continue on timeout)
- run() sets up logging via log_setup.setup_logging, records run start datetime/monotonic time
- Model ID resolution: checks AVAILABLE_MODELS by key, falls back to matching info["id"], defaults to clip if not found

## Concepts
- CLI orchestrator
- model resolution
- error handling prompt

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/app.py`

_Importance: 6 · Confidence: 1_
