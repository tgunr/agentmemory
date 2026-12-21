---
type: FileRead
title: CLI menu reuses headless run for model and XMP output
description: Interactive imgtagplus menu builds an argparse.Namespace and calls imgtagplus.app.run
resource: agentmemory://observation/obs_muptxrnt_02187496b204
tags: ["Python CLI menu", "argparse.Namespace", "headless execution", "XMP metadata", "imgtagplus", "fileread"]
timestamp: 2026-10-01T17:50:18.949544+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 3
confidence: 1
---
# Summary

The interactive CLI menu delegates image tagging to the same headless application entry point by constructing an argparse.Namespace from menu choices. This keeps interactive and argparse modes synchronized while allowing model ID and XMP output directory customization. The run is paused after execution so the user can return to the menu.

## Facts
- Lines 245-274 of cli.py show interactive model selection and an XMP output directory prompt before execution.
- The code prints available model IDs and names using m['id'] and m['name'], then prompts for a model ID with default 'clip'; blank input uses 'clip'.
- It prompts for an XMP output directory and sets output_dir to None when left blank, meaning files should go alongside source files.
- It constructs argparse.Namespace with input=Path(input_path), recursive=True, threshold=0.25, max_tags=20, silent=False, continue_on_error=True, log_file=None, model_dir=None, model_id=model_id, and output_dir=output_dir.
- It imports run from imgtagplus.app, calls run(args), then waits for Enter to return to the menu.
- Choice '0' or q/quit/exit prints Goodbye and breaks the menu loop.

## Concepts
- Python CLI menu
- argparse.Namespace
- headless execution
- XMP metadata
- imgtagplus

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`

_Importance: 3 · Confidence: 1_
