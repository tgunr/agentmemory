---
type: FileRead
title: Read end of imgtagplus/cli.py (lines 378-462)
description: CLI argument definitions and main() dispatch logic
resource: agentmemory://observation/obs_muptz9vd_ff685874fa45
tags: ["argparse CLI argument parsing", "interactive TUI menu dispatch", "server daemon lifecycle commands", "headless tagging mode", "lazy imports", "fileread"]
timestamp: 2026-10-01T17:51:29.206126+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 4
confidence: 1
---
# Summary

Read the tail of cli.py to understand the CLI's argument parsing and dispatch logic. The main() function routes between interactive TUI/menu mode, server lifecycle commands, and headless tagging, with lazy imports to keep startup fast.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py, 462 total lines, 16634 bytes
- Arguments shown: --continue-on-error (store_true, default False), --input-timeout (int, default 30), --log-file (Path, default None), --no-tui (store_true, default False)
- main() enters interactive mode when no explicit flags are given, preferring Textual TUI (launch_tui) then falling back to run_interactive_menu()
- IMGTAGPLUS_NO_TUI env var disables TUI; values "", "0", "false", "False" are treated as falsy
- Server flags (start/stop/restart_server) are handled before headless tagging and exit immediately after
- Headless tagging requires -i/--input and lazily imports run from imgtagplus.app

## Concepts
- argparse CLI argument parsing
- interactive TUI menu dispatch
- server daemon lifecycle commands
- headless tagging mode
- lazy imports

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`

_Importance: 4 · Confidence: 1_
