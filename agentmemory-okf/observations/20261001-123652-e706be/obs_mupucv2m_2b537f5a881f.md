---
type: FileRead
title: Read TUI keyboard actions, button handlers, and TaggingScreen
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py lines 160+
resource: agentmemory://observation/obs_mupucv2m_2b537f5a881f
tags: ["Textual TUI", "server daemon management", "button handlers", "worker callbacks", "TaggingScreen", "fileread"]
timestamp: 2026-10-01T18:02:03.210230+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 4
confidence: 1
---
# Summary

Read the middle section of tui.py revealing the server control actions, button-to-action mappings, threaded worker callbacks that start/stop/restart the server daemon, and the start of the TaggingScreen form UI. This shows how the Textual TUI orchestrates server lifecycle and tagging workflows.

## Facts
- File read: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py, offset 160, limit 100
- Keyboard actions defined: action_refresh, action_start_sandbox, action_start_ffsa, action_stop_server, action_restart_server, action_open_tagging
- Button handlers map #btn-action-1 through #btn-action-5 to the above actions
- Worker callbacks _do_start_sandbox/_do_start_ffsa call start_server_daemon(ffsa=...) and notify via call_from_thread
- _do_stop calls stop_server_daemon(); _do_restart calls restart_server_daemon()
- TaggingScreen class defined with bindings escape/back and ctrl+enter/submit
- TaggingScreen.compose builds a ScrollableContainer form with image directory Input and model selection from AVAILABLE_MODELS

## Concepts
- Textual TUI
- server daemon management
- button handlers
- worker callbacks
- TaggingScreen

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py`

_Importance: 4 · Confidence: 1_
