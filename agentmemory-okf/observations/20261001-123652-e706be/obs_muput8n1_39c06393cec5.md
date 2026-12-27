---
type: file_edit
title: Consolidate TUI server keybindings to start_server
description: imgtagplus/tui.py BINDINGS updated
resource: agentmemory://observation/obs_muput8n1_39c06393cec5
tags: ["TUI keybindings", "Textual BINDINGS", "server lifecycle", "file_edit"]
timestamp: 2026-10-01T18:14:47.279019+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

Consolidated the two separate server-start keybindings (sandbox and ffsa) into a single start_server action, so both keys 1 and 2 now invoke start_server. This simplifies the dashboard controls after presumably merging sandbox/ffsa server modes into one unified start path.

## Facts
- File modified: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py
- Binding "1" changed from action start_sandbox to start_server
- Binding "2" changed from action start_ffsa to start_server
- Bindings "3" (stop_server), "4" (restart_server), "5" (open_tagging) unchanged
- Lint status: ok

## Concepts
- TUI keybindings
- Textual BINDINGS
- server lifecycle

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py`

_Importance: 5 · Confidence: 1_
