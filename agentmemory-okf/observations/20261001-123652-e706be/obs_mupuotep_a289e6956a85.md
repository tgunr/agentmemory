---
type: FileRead
title: Read cli.py lines 330-408: CLI argument parsing and main dispatch
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py
resource: agentmemory://observation/obs_mupuotep_a289e6956a85
tags: ["CLI argument parsing (argparse)", "interactive TUI / plain menu dispatch", "server daemon lifecycle commands", "headless tagging invocation", "fileread"]
timestamp: 2026-10-01T18:11:20.923403+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 3
confidence: 1
---
# Summary

Read the tail of cli.py showing argument definitions for timeout, log file, and TUI disabling, plus the main() dispatch logic. The CLI supports interactive TUI/menu mode, server daemon management, and headless tagging, with lazy imports for performance. This reveals the entry-point architecture of the imgtagplus fork.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py, total_lines=408, file_size=14395
- Read offset 330, limit 80; content covers lines 330-408, not truncated
- Arguments defined: --input-timeout (type=int, default=30), -l/--log-file (type=Path, default=None), --no-tui (action=store_true, default=False)
- main() function dispatches: interactive TUI via imgtagplus.tui.launch_tui, plain interactive menu via run_interactive_menu(), server lifecycle (start/stop/restart daemon), or headless tagging via imgtagplus.app.run
- Interactive mode detected when no explicit flags present (excluding --no-tui); Ctrl+C handled gracefully in menu; IMGTAGPLUS_NO_TUI env var checked
- Server flags (start_server/stop_server/restart_server) handled before tagging; -i/--input required for headless tagging
- Lazy import of imgtagplus.app.run to keep CLI parsing fast

## Concepts
- CLI argument parsing (argparse)
- interactive TUI / plain menu dispatch
- server daemon lifecycle commands
- headless tagging invocation

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`

_Importance: 3 · Confidence: 1_
