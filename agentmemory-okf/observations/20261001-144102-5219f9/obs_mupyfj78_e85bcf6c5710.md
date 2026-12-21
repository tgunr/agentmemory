---
type: FileRead
title: Read imgtagplus/app.py main orchestrator
description: read_file on /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
resource: agentmemory://observation/obs_mupyfj78_e85bcf6c5710
tags: ["Python module", "CLI pipeline", "tagging pipeline", "error handling", "fileread"]
timestamp: 2026-10-01T19:56:06.255267+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 5
confidence: 1
---
# Summary

Read the main orchestrator module of ImgTagPlus. It exposes run() as the CLI-called pipeline entry point and defines helpers for tagger dispatch, runtime formatting, and interactive error recovery with timeout/auto-continue semantics. Understanding this file is key to understanding how scanning, tagging, metadata writing, and monitoring are coordinated.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
- Module is the main orchestrator for ImgTagPlus, tying together scanning, tagging, metadata writing, monitoring, and error handling
- Defines run() entry point called by the CLI, executes the full tagging pipeline
- Helper functions: _tag_with, _format_runtime, _prompt_on_error
- _tag_with dispatches to tagger.tag_image with tags/threshold for precompute-capable taggers, or max_tags only for Florence-2 VLMs
- _prompt_on_error supports silent mode, --continue-on-error, and interactive Y/n prompts with timeout auto-continue
- Imports from imgtagplus.converter, metadata, monitor, profiler, scanner, tags modules

## Concepts
- Python module
- CLI pipeline
- tagging pipeline
- error handling

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
