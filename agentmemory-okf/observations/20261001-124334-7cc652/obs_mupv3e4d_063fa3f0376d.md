---
type: FileRead
title: Read ImgTagPlus main orchestrator app.py
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
resource: agentmemory://observation/obs_mupv3e4d_063fa3f0376d
tags: ["Python CLI orchestration", "image tagging pipeline", "interactive error prompting with timeout", "model ID resolution fallback", "fileread"]
timestamp: 2026-10-01T18:22:40.953655+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 4
confidence: 1
---
# Summary

Read the main orchestrator file app.py from the ImgTagPlus fork. The file centralizes the tagging pipeline in run(), includes helper functions for runtime formatting and interactive error prompting with timeout, and resolves model configuration with fallback support for raw Hugging Face model IDs.

## Facts
- app.py is the main orchestrator tying together scanning, tagging, metadata writing, monitoring, and error handling into a single run() function called by the CLI.
- Defines _format_runtime() to format elapsed seconds as HH:MM:SS.
- Defines _prompt_on_error() for interactive user confirmation after errors, with silent mode, --continue-on-error flag, and timeout-based auto-continue via a daemon thread.
- run() accepts argparse.Namespace and optional progress_callback, returns an exit code, sets up logging, and resolves model_id with a fallback check against Hugging Face IDs in AVAILABLE_MODELS.
- Imports from imgtagplus.metadata (write_xmp), imgtagplus.monitor (Monitor), imgtagplus.profiler (AVAILABLE_MODELS), imgtagplus.scanner (scan), and imgtagplus.tags (TAGS).

## Concepts
- Python CLI orchestration
- image tagging pipeline
- interactive error prompting with timeout
- model ID resolution fallback

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 4 · Confidence: 1_
