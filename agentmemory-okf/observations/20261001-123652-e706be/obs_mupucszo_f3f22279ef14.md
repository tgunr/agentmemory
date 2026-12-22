---
type: FileRead
title: Read Textual TUI file tui.py lines 60-140
description: imgtagplus-fork TUI application source
resource: agentmemory://observation/obs_mupucszo_f3f22279ef14
tags: ["Textual TUI framework", "Python GUI application", "Server status dashboard", "fileread"]
timestamp: 2026-10-01T18:02:00.512893+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 3
confidence: 1
---
# Summary

Read lines 60-140 of the imgtagplus TUI module, revealing message classes for progress and completion events, a server status card widget, and the main dashboard screen with keyboard bindings and action buttons. This establishes the Textual-based UI structure for controlling a web UI server and launching tagging tasks.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py
- Defines ProgressUpdate and TaggingComplete message classes for inter-component communication
- ServerStatusCard widget displays Web UI running/stopped status with Full File Access or Sandbox Access mode
- DashboardScreen binds keys 1-4 for server start/stop/restart, key 5/t for tagging, r for refresh, q for quit
- Dashboard compose yields Header, ServerStatusCard, action panel with buttons, and Footer
- Uses Textual framework with Static, Screen, Label, Button, Binding, ComposeResult

## Concepts
- Textual TUI framework
- Python GUI application
- Server status dashboard

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py`

_Importance: 3 · Confidence: 1_
