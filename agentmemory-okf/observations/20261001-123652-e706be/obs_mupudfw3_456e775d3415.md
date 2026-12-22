---
type: FileRead
title: TUI tagging run and progress screen
description: imgtagplus/tui.py lines 260-349 of 491
resource: agentmemory://observation/obs_mupudfw3_456e775d3415
tags: ["Textual TUI", "TaggingProgressScreen", "argparse.Namespace", "threading.Event", "fileread"]
timestamp: 2026-10-01T18:02:30.186214+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 4
confidence: 1
---
# Summary

Read the middle section of the Textual TUI file, revealing how the tagging configuration screen gathers user inputs, validates defaults, constructs run arguments, and transitions to a live progress screen that runs the headless tagging job in a worker thread with cancellation support.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py, 19656 bytes, 491 total lines
- _run() collects UI values: input path, model select, output dir, threshold (default 0.25), max_tags (default 20), recursive switch
- _run() builds argparse.Namespace with input, recursive, threshold, max_tags, silent=False, continue_on_error=True, model_id, output_dir, overwrite=False
- _run() pushes TaggingProgressScreen(run_args, model_name, path_str) onto the app screen stack
- TaggingProgressScreen uses threading.Event for cancel, _done flag, and displays model/path metadata in compose()

## Concepts
- Textual TUI
- TaggingProgressScreen
- argparse.Namespace
- threading.Event

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py`

_Importance: 4 · Confidence: 1_
