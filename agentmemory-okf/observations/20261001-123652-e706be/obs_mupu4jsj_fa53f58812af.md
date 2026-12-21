---
type: FileRead
title: Read Textual TUI implementation for ImgTagPlus
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py
resource: agentmemory://observation/obs_mupu4jsj_fa53f58812af
tags: ["Textual TUI", "terminal UI", "server daemon management", "imgtagplus", "fileread"]
timestamp: 2026-10-01T17:55:35.337840+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

Read the TUI module for ImgTagPlus, which replaces a plain print/input loop with a Textual-based terminal UI. The file contains server status monitoring, a dashboard screen with keyboard shortcuts for server lifecycle management, and custom messages for progress and tagging completion. It integrates with the existing CLI daemon functions and profiler module.

## Facts
- File implements keyboard-driven terminal UI using Textual framework
- Styled after shadcn/basecoat-ui neutral zinc palette matching web frontend
- Entry point is launch_tui()
- Imports server daemon controls from imgtagplus.cli: start_server_daemon, stop_server_daemon, restart_server_daemon, _get_server_pid, _is_process_running, _load_server_config
- Imports AVAILABLE_MODELS from imgtagplus.profiler
- Defines ServerStatusCard widget showing running/stopped status with URL and access mode
- Defines DashboardScreen with key bindings 1-5 for server start/stop/restart and tagging
- Defines ProgressUpdate and TaggingComplete custom message classes

## Concepts
- Textual TUI
- terminal UI
- server daemon management
- imgtagplus

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py`

_Importance: 5 · Confidence: 1_
