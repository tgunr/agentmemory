---
type: file_edit
title: Simplified server-detected notification in TUI
description: Removed mode display from "Web UI already running" notice
resource: agentmemory://observation/obs_mupuv6an_f5fac70ccede
tags: ["TUI notification", "server status", "file_edit"]
timestamp: 2026-10-01T18:16:17.564284+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 4
confidence: 1
---
# Summary

The TUI startup notice that fires when a server is already running was simplified to drop the access-mode label. Previously it loaded server config to determine whether "Full File Access" or "Sandbox Access" mode was active; now it just reports the URL.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py (line ~131)
- Removed _load_server_config() call and ffsa mode determination
- Notification now shows only URL without "(Full File Access/Sandbox Access)" suffix

## Concepts
- TUI notification
- server status

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py`

_Importance: 4 · Confidence: 1_
