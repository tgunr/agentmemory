---
type: file_edit
title: Simplify TUI server status display
description: Patch to imgtagplus/tui.py removing config-derived mode and sandbox path from the running status line
resource: agentmemory://observation/obs_muput8gb_e653dc83bc8d
tags: ["TUI status display", "Rich markup formatting", "server status helper", "server configuration loading", "file_edit"]
timestamp: 2026-10-01T18:14:47.048920+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 4
confidence: 1
---
# Summary

A patch simplified the TUI's server status line so it no longer reads server configuration to append access mode and sandbox directory details. The running state now shows only the server URL, while the stopped state remains unchanged. This reduces config loading on display updates but removes that information from the UI.

## Facts
- Edited file: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py
- Removed loading of server config via _load_server_config() when computing the running status text
- Removed "Full File Access"/"Sandbox Access" mode string and sandbox_dir suffix from the status detail
- Running status now renders as a green ● marker plus URL only: [bold green]● Running[/bold green]  {url}
- Stopped branch unchanged: [bold red]● Stopped[/bold red]
- Patch applied successfully; lint status ok with no output

## Concepts
- TUI status display
- Rich markup formatting
- server status helper
- server configuration loading

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py`

_Importance: 4 · Confidence: 1_
