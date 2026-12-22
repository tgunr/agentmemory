---
type: FileRead
title: Read first 60 lines of TUI module (tui.py)
description: imgtagplus Textual TUI source file, truncated at line 60 of 491
resource: agentmemory://observation/obs_mupudfvy_7f37553218da
tags: ["Textual TUI", "terminal UI", "shadcn/basecoat-ui", "imgtagplus", "fileread"]
timestamp: 2026-10-01T18:02:30.183592+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 3
confidence: 1
---
# Summary

Read the first 60 lines of tui.py, a Textual-based TUI for ImgTagPlus that replaces the plain print/input loop with a keyboard-driven terminal UI matching the web frontend styling. The file imports Textual components and server management utilities, defines a server status helper, and begins message class definitions before truncation. Content is truncated at line 60 of 491.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py
- Total lines: 491, file size: 19656 bytes, content truncated
- Module provides keyboard-driven terminal UI styled after shadcn/basecoat-ui neutral zinc palette
- Entry point: launch_tui()
- Imports Textual widgets: Button, Footer, Header, Input, Label, Log, ProgressBar, Rule, Select, Static, Switch
- Imports server daemon functions from imgtagplus.cli (start/stop/restart_server_daemon, _get_server_pid, _is_process_running, _load_server_config)
- Imports AVAILABLE_MODELS from imgtagplus.profiler
- Defines _server_status() helper returning (is_running, url_or_none)
- Defines ProgressUpdate Message class (definition truncated)
- Hint: use offset=61 to continue reading remaining 431 lines

## Concepts
- Textual TUI
- terminal UI
- shadcn/basecoat-ui
- imgtagplus

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py`

_Importance: 3 · Confidence: 1_
