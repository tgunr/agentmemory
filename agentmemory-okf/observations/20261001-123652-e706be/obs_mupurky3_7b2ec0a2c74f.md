---
type: FileRead
title: Read DashboardScreen TUI code in tui.py
description: lines 85-130 of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py
resource: agentmemory://observation/obs_mupurky3_7b2ec0a2c74f
tags: ["Textual TUI", "server status dashboard", "key bindings", "fileread"]
timestamp: 2026-10-01T18:13:29.927378+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 4
confidence: 1
---
# Summary

Read portion of tui.py revealing the Textual-based TUI dashboard for controlling a web UI server. The DashboardScreen manages server start/stop/restart via key bindings and buttons, displays running status with access mode, and supports keyboard navigation between action buttons.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py
- refresh_status() queries #status-detail Label, calls _server_status() and _load_server_config(), displays mode as "Full File Access" or "Sandbox Access" with optional sandbox_dir
- DashboardScreen class defines BINDINGS: 1=start_sandbox, 2=start_ffsa, 3=stop_server, 4=restart_server, 5/open_tagging=Tag Images, r=refresh, q=quit
- Dashboard compose yields ServerStatusCard and action panel with buttons for Start Web UI (Sandbox/Full File Access), Stop/Restart Web UI Server, Run Tagging Task
- on_mount refreshes status card, focuses first button, and notifies if server already running
- on_key implements arrow-key navigation cycling through .action-btn buttons

## Concepts
- Textual TUI
- server status dashboard
- key bindings

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py`

_Importance: 4 · Confidence: 1_
