---
type: FileRead
title: Read ImgTagPlus main orchestrator app.py
description: Main pipeline module with run() function and error handling utilities
resource: agentmemory://observation/obs_mupufzqm_f8806d871f1e
tags: ["CLI orchestration pipeline", "error handling with timeout prompts", "model ID resolution", "fileread"]
timestamp: 2026-10-01T18:04:29.227072+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 2
confidence: 1
---
# Summary

Read the top portion of app.py, the central orchestrator for ImgTagPlus. It exposes utility functions for runtime formatting and interactive error recovery, plus the run() entry point that configures logging and resolves the model identifier before continuing into the tagging pipeline (content was truncated).

## Facts
- app.py is the main orchestrator tying together scanning, tagging, metadata writing, monitoring, and error handling into a single run() function called by the CLI
- Imports: argparse, logging, threading, time, datetime, pathlib, typing; internal modules: logger, metadata.write_xmp, monitor.Monitor, profiler.AVAILABLE_MODELS, scanner.scan, tags.TAGS
- _format_runtime(seconds) formats elapsed time as HH:MM:SS
- _prompt_on_error(message, timeout, silent, continue_on_error) handles interactive error prompts with timeout auto-continue, silent-mode abort, and continue_on_error bypass
- run(args: argparse.Namespace, progress_callback=None) -> int sets up logging, records run start time, and resolves model_id from args with fallback to matching Hugging Face IDs in AVAILABLE_MODELS
- File content was truncated after the logging setup and model resolution section

## Concepts
- CLI orchestration pipeline
- error handling with timeout prompts
- model ID resolution

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 2 · Confidence: 1_
