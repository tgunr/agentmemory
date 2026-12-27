---
type: FileRead
title: Read imgtagplus/app.py
description: Main orchestrator for the ImgTagPlus tagging pipeline
resource: agentmemory://observation/obs_muwd76kn_f47b8417b6e1
tags: ["CLI pipeline orchestration", "model resolution", "interactive error prompt", "fileread"]
timestamp: 2026-10-06T07:36:07.940760+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 4
confidence: 1
---
# Summary

imgtagplus/app.py is the central orchestrator tying together scanning, tagging, metadata writing, monitoring, and error handling. The visible portion shows runtime formatting, interactive error-continuation logic, logging initialization, and model resolution behavior.

## Facts
- File defines run(args, progress_callback) as the full tagging pipeline entry point.
- _format_runtime converts elapsed seconds into HH:MM:SS.
- _prompt_on_error supports --continue-on-error, silent abort, and interactive timeout prompting.
- run() initializes logging and run timestamps before processing.
- Model ID resolution checks AVAILABLE_MODELS, falls back to matching raw Hugging Face IDs, then defaults to clip.
- The provided file content was truncated after line 109.

## Concepts
- CLI pipeline orchestration
- model resolution
- interactive error prompt

## Files
- `imgtagplus/app.py`

_Importance: 4 · Confidence: 1_
