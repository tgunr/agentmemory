---
type: FileRead
title: Read ImgTagPlus app.py orchestrator
description: Main entry point logic for scanning, tagging, metadata writing, and error handling
resource: agentmemory://observation/obs_mupvnpu4_0028f2df1004
tags: ["Python CLI orchestration", "image metadata tagging pipeline", "error handling and interactive prompts", "model resolution", "fileread"]
timestamp: 2026-10-01T18:38:29.253091+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 3
confidence: 1
---
# Summary

The file read exposes ImgTagPlus's central pipeline orchestrator, showing how CLI arguments are used for logging, model resolution, and error continuation. This is important for understanding how scanning, tagging, metadata writing, and monitoring are wired together.

## Facts
- app.py is the main orchestrator for ImgTagPlus and defines run(args, progress_callback=None) returning an exit code.
- It imports scan from imgtagplus.scanner, Monitor from imgtagplus.monitor, write_xmp from imgtagplus.metadata, TAGS from imgtagplus.tags, and AVAILABLE_MODELS from imgtagplus.profiler.
- run() initializes logging through log_setup.setup_logging(log_file=args.log_file, silent=args.silent) and records run start time using datetime.now().astimezone() and time.monotonic().
- It resolves the model ID from args.model_id, defaulting to clip, then looks it up in AVAILABLE_MODELS and falls back to matching info["id"] for raw Hugging Face IDs.
- _prompt_on_error returns True when continue_on_error is set, aborts in silent mode, otherwise prompts with a timeout using a daemon thread and input(), auto-continuing on timeout and returning True on exceptions.
- _format_runtime converts elapsed seconds into HH:MM:SS.

## Concepts
- Python CLI orchestration
- image metadata tagging pipeline
- error handling and interactive prompts
- model resolution

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 3 · Confidence: 1_
