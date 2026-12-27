---
type: FileRead
title: Read imgtagplus CLI menu implementation
description: Lines 131-205 of cli.py showing interactive menu and server management
resource: agentmemory://observation/obs_mupuoteo_bed5e1b03bca
tags: ["CLI interactive menu", "Server daemon lifecycle (start/stop/restart)", "Headless tagging task", "Python argparse", "fileread"]
timestamp: 2026-10-01T18:11:20.922250+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

Read a section of the imgtagplus CLI module containing the interactive menu loop and server daemon control functions. The menu offers options to start/stop/restart the web UI server in sandbox or full file access modes, plus a headless tagging task that reuses the argparse-based execution path to keep behavior aligned between interactive and non-interactive CLI modes. The content was truncated at line 205 of 408, requiring a follow-up read at offset 206 to see the rest of the file.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py
- File is 408 lines total, 14395 bytes; read returned lines 131-205 (truncated)
- Visible functions: restart_server_daemon(), print_menu(), run_interactive_menu()
- Menu options: [1] Start Sandbox Access, [2] Start Full File Access, [3] Stop, [4] Restart, [5] Run Tagging Task (Headless), [0] Exit
- Web UI status URL: http://127.0.0.1:5000; status displayed with ANSI green (Running) / red (Stopped) codes
- Server config keys referenced: ffsa (Full File Access), sandbox_dir
- Headless tagging task imports AVAILABLE_MODELS from imgtagplus.profiler, defaults model to "clip"
- Headless execution reuses argparse.Namespace with input path, recursive=True, threshold=0.25, max_tags=20
- Read truncated at line 205; hint suggests continuing at offset=206

## Concepts
- CLI interactive menu
- Server daemon lifecycle (start/stop/restart)
- Headless tagging task
- Python argparse

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`

_Importance: 5 · Confidence: 1_
