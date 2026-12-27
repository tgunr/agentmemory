---
type: FileRead
title: Read tui.py lines 85-162: Dashboard screen and server status card
description: imgtagplus-fork TUI module, offset 85, limit 140
resource: agentmemory://observation/obs_mupthyli_73ce628800fa
tags: ["Textual TUI framework", "Dashboard screen", "Server status card", "Sandbox Access / Full File Access", "Python", "fileread"]
timestamp: 2026-10-01T17:38:01.442055+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 3
confidence: 1
---
# Summary

Read lines 85-162 of the project's TUI module, revealing the DashboardScreen structure and server status refresh logic. The code uses the Textual framework with Rich markup for status display and supports both Sandbox and Full File Access server modes. This establishes the UI shell for controlling the web UI server and launching tagging tasks.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py
- refresh_status() queries #status-detail Label and displays server state using _server_status() and _load_server_config()
- Status shows Full File Access when cfg.get("ffsa") is true, otherwise Sandbox Access; optional sandbox_dir shown in parentheses
- DashboardScreen is a Textual Screen with bindings: 1=start_sandbox, 2=start_ffsa, 3=stop_server, 4=restart_server, 5=t=open_tagging, r=refresh, q=app.quit
- compose() yields Header, ServerStatusCard, Vertical action panel with 4 server buttons + accented Run Tagging button, then Footer
- on_mount() refreshes status card, focuses #btn-action-1, and notifies if server already running
- on_key() handles up/down arrow navigation among .action-btn buttons with wrap-around

## Concepts
- Textual TUI framework
- Dashboard screen
- Server status card
- Sandbox Access / Full File Access
- Python

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py`

_Importance: 3 · Confidence: 1_
