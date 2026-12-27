---
type: file_edit
title: Remap TUI action buttons to server start/stop
description: imgtagplus/tui.py button handlers updated
resource: agentmemory://observation/obs_mupuve89_12642c43caa2
tags: ["Textual TUI button handlers", "server lifecycle controls", "file_edit"]
timestamp: 2026-10-01T18:16:27.846233+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

The TUI button wiring was simplified so action button 1 starts the server and action button 3 stops it. The previous sandbox and FFSA start handlers were removed from this button block.

## Facts
- Removed the handler for #btn-action-2 that called action_start_ffsa()
- Changed #btn-action-1 from action_start_sandbox() to action_start_server()
- Kept #btn-action-3 mapped to action_stop_server()
- File modified: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py

## Concepts
- Textual TUI button handlers
- server lifecycle controls

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py`

_Importance: 5 · Confidence: 1_
