---
type: FileRead
title: Read core tagging pipeline functions from app.py
description: Lines 136-235 of imgtagplus app.py
resource: agentmemory://observation/obs_muqnzyd1_501a863e4ed4
tags: ["image tagging pipeline", "CLIP tagger", "Florence-2 VLM", "error handling with timeout", "fileread"]
timestamp: 2026-10-02T07:51:49.426795+00:00
source: agentmemory
session_id: 20261002_023304_bccec3
importance: 5
confidence: 1
---
# Summary

Read a section of app.py containing the core tagging pipeline functions: _tag_with for invoking taggers with model-specific args, _format_runtime for time display, _prompt_on_error for interactive error handling with auto-continue timeout, and run() which orchestrates the full pipeline including logging setup and model ID resolution from the AVAILABLE_MODELS registry.

## Facts
- File read: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py, offset 136, limit 100
- _tag_with runs active tagger against image_path; CLIP uses tags/threshold/max_tags, Florence-2 VLMs ignore them
- _format_runtime formats elapsed seconds as HH:MM:SS
- _prompt_on_error handles interactive error recovery with timeout, silent mode, and continue_on_error flag
- run() executes full tagging pipeline, sets up logging, resolves model_id from args or AVAILABLE_MODELS registry

## Concepts
- image tagging pipeline
- CLIP tagger
- Florence-2 VLM
- error handling with timeout

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
