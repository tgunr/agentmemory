---
type: FileRead
title: Read imgtagplus CLI argument parser and main() dispatch
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py lines 252-351 of 382
resource: agentmemory://observation/obs_mupwnb6y_718f8c40df71
tags: ["argparse CLI argument parsing", "Textual TUI", "headless image tagging", "fileread"]
timestamp: 2026-10-01T19:06:09.892689+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 4
confidence: 1
---
# Summary

Read the middle section of imgtagplus/cli.py showing CLI argument definitions and the beginning of main() dispatch logic. The CLI supports headless tagging with model/threshold/max-tags options and falls back to an interactive Textual TUI unless --no-tui or IMGTAGPLUS_NO_TUI is set. More content remains at offset 352.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py, 382 lines total, 13194 bytes
- Lines 252-351 show argparse argument definitions for recursive, output-dir, model-id (default clip), threshold (default 0.25), max-tags (default 20), model-dir, overwrite, silent, continue-on-error, input-timeout (default 30), log-file, and no-tui flags
- main() function starts at line 334, dispatching to interactive menu, server lifecycle commands, or headless tagging based on presence of flags
- Interactive mode defaults unless explicit flags are present; checks IMGTAGPLUS_NO_TUI env var and --no-tui flag before launching Textual TUI from imgtagplus.tui
- Read was truncated at line 351; hint indicates continue reading at offset=352

## Concepts
- argparse CLI argument parsing
- Textual TUI
- headless image tagging

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`

_Importance: 4 · Confidence: 1_
