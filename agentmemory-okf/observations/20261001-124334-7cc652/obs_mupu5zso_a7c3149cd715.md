---
type: FileRead
title: Read main orchestrator module imgtagplus/app.py
description: Forked ImgTagPlus project at /Users/davec/Desktop/DXF/imgtagplus-fork
resource: agentmemory://observation/obs_mupu5zso_a7c3149cd715
tags: ["Python CLI pipeline orchestration", "imgtagplus", "error handling with timeout", "fileread"]
timestamp: 2026-10-01T17:56:42.741481+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

Read the first ~108 lines of app.py, the main orchestrator for the ImgTagPlus project. The module defines run() which sets up logging, resolves model IDs, and coordinates the tagging pipeline. It also includes _prompt_on_error() for interactive error handling with timeout-based auto-continue. This is core architectural code for understanding how the CLI drives image tagging.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
- Module is the main orchestrator tying together scanning, tagging, metadata writing, monitoring, and error handling into a single run() function called by the CLI
- run(args: argparse.Namespace, progress_callback) -> int executes the full tagging pipeline and returns an exit code
- _prompt_on_error() handles interactive error continuation with timeout auto-continue behavior
- Model ID resolution supports internal keys or raw Hugging Face IDs with fallback to clip
- Imports from imgtagplus: logger, metadata.write_xmp, monitor.Monitor, profiler.AVAILABLE_MODELS, scanner.scan, tags.TAGS

## Concepts
- Python CLI pipeline orchestration
- imgtagplus
- error handling with timeout

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
