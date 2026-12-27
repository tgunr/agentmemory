---
type: FileRead
title: Read imgtagplus CLI interactive menu and parser setup
description: Lines 215-284 of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py (462 total lines, truncated)
resource: agentmemory://observation/obs_muptidz6_12b9737622fd
tags: ["CLI interactive menu", "argparse namespace", "headless image tagging", "imgtagplus.app.run entry point", "fileread"]
timestamp: 2026-10-01T17:38:21.374318+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 4
confidence: 1
---
# Summary

Read the interactive menu and argument parser construction from imgtagplus/cli.py. The menu is deliberately thin, delegating actual work to imgtagplus.app.run() so interactive and argparse modes stay aligned. The headless tagging path collects user input for directory, model, and output, then constructs a Namespace with fixed defaults (threshold=0.25, max_tags=20, recursive=True, continue_on_error=True) before invoking run().

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py
- Total lines: 462; file size: 16634 bytes; read offset 215, limit 70, truncated
- run_interactive_menu() implements a thin CLI loop that reuses imgtagplus.app.run() for headless execution
- Menu options: 1=start daemon (ffsa=False), 2=start daemon (ffsa=True), 3=stop daemon, 4=restart daemon, 5=headless tagging task, 0/q/quit/exit=quit
- Headless tagging option (choice 5) prompts for input directory, model ID (default 'clip'), and output directory, then builds an argparse.Namespace and calls run(args)
- build_parser() function begins at line 278, constructing an argparse.ArgumentParser with prog='imgtagplus'

## Concepts
- CLI interactive menu
- argparse namespace
- headless image tagging
- imgtagplus.app.run entry point

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`

_Importance: 4 · Confidence: 1_
