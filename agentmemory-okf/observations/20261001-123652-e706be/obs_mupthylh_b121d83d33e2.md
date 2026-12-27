---
type: FileRead
title: Read CLI main entrypoint and argument parsing logic
description: imgtagplus/cli.py lines 398-462
resource: agentmemory://observation/obs_mupthylh_b121d83d33e2
tags: ["CLI argument parsing", "interactive TUI", "headless tagging", "server daemon", "lazy imports", "fileread"]
timestamp: 2026-10-01T17:38:01.441107+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 4
confidence: 1
---
# Summary

Read the end of cli.py showing the main dispatch logic. The file handles interactive TUI/menu mode, server daemon lifecycle commands, and headless tagging. This reveals the entry point architecture and how the CLI chooses between interactive and headless operation.

## Facts
- --no-tui flag added to argument parser with store_true action, default False
- main() dispatches to interactive menu, server lifecycle commands, or headless tagging
- Interactive mode detected when no explicit flags present (excluding --no-tui)
- TUI launched via imgtagplus.tui.launch_tui if textual installed, falls back to plain menu on ImportError
- Server commands start_server, stop_server, restart_server handled before tagging runs
- Headless tagging requires -i/--input argument, parser.error otherwise
- Lazy import of imgtagplus.app.run to keep CLI parsing fast
- File is 462 lines total, 16634 bytes

## Concepts
- CLI argument parsing
- interactive TUI
- headless tagging
- server daemon
- lazy imports

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`

_Importance: 4 · Confidence: 1_
