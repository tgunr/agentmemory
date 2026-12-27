---
type: FileRead
title: Read main orchestrator app.py for ImgTagPlus
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
resource: agentmemory://observation/obs_muptpwoy_09d211dd2048
tags: ["Python CLI orchestration", "image tagging pipeline", "error handling with timeout", "Hugging Face model resolution", "fileread"]
timestamp: 2026-10-01T17:44:12.221386+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 3
confidence: 1
---
# Summary

The agent read app.py, the central entry point for ImgTagPlus. The file exposes a run() pipeline function that coordinates the full tagging workflow, plus helpers for runtime formatting and timed interactive error prompts. This establishes the core CLI orchestration pattern for the project.

## Facts
- app.py is the main orchestrator tying together scanning, tagging, metadata writing, monitoring, and error handling into a single run() function called by the CLI.
- Contains _format_runtime() helper that formats elapsed seconds as HH:MM:SS.
- Contains _prompt_on_error() for interactive error recovery with timeout auto-continue support, silent mode, and --continue-on-error flag handling.
- run() accepts argparse.Namespace and optional progress_callback, returns an exit code, sets up logging, and resolves model ID from AVAILABLE_MODELS with fallback to Hugging Face ID lookup.
- Imports from imgtagplus submodules: logger, metadata.write_xmp, monitor.Monitor, profiler.AVAILABLE_MODELS, scanner.scan, tags.TAGS.

## Concepts
- Python CLI orchestration
- image tagging pipeline
- error handling with timeout
- Hugging Face model resolution

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 3 · Confidence: 1_
