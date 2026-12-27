---
type: FileRead
title: Read imgtagplus TUI module (first 85 lines)
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py
resource: agentmemory://observation/obs_muptidz6_e07bb8bb89bd
tags: ["Textual TUI", "shadcn/basecoat-ui design system", "custom Textual messages", "server daemon management", "fileread"]
timestamp: 2026-10-01T17:38:21.374236+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

Read the first 85 lines of the ImgTagPlus Textual TUI module. The file implements a keyboard-driven terminal UI replacing the print/input loop, with server status display, custom messages for progress/tagging completion, and integration with the imgtagplus CLI server daemon and profiler. Output was truncated at line 85 of 491.

## Facts
- File is a Textual TUI for ImgTagPlus interactive manager, styled after shadcn/basecoat-ui neutral zinc palette
- Entry point is launch_tui(); file has 491 total lines, 19656 bytes, only first 85 lines shown
- Imports textual widgets (Button, Footer, Header, Input, Label, Log, ProgressBar, Rule, Select, Static, Switch) and containers
- Imports imgtagplus.cli server daemon functions (_get_server_pid, _is_process_running, _load_server_config, restart_server_daemon, start_server_daemon, stop_server_daemon) and imgtagplus.profiler.AVAILABLE_MODELS
- Defines custom messages ProgressUpdate and TaggingComplete for inter-widget communication
- ServerStatusCard widget displays server status (Web UI Server / http://127.0.0.1:5000) with _server_status() helper

## Concepts
- Textual TUI
- shadcn/basecoat-ui design system
- custom Textual messages
- server daemon management

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py`

_Importance: 5 · Confidence: 1_
