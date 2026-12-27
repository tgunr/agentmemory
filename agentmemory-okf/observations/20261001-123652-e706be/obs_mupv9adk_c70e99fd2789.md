---
type: FileRead
title: Read ARCHITECTURE.md TUI flow section
description: Lines 92-106 of docs/ARCHITECTURE.md
resource: agentmemory://observation/obs_mupv9adk_c70e99fd2789
tags: ["Textual TUI", "terminal UI", "server daemon management", "fileread"]
timestamp: 2026-10-01T18:27:16.036933+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 2
confidence: 1
---
# Summary

Read a section of the architecture docs describing the interactive Textual TUI flow: how it launches, server management, tagging screen, key UX behaviors, and quit confirmation modal. File is 245 lines total; only lines 92-106 shown.

## Facts
- Running imgtagplus with no arguments launches tui.py's Textual terminal UI (ImgTagPlusApp)
- TUI can start web server in sandbox or full filesystem mode, stop/restart daemon, open TaggingScreen running imgtagplus.app.run() headlessly with live progress
- Arrow keys navigate action buttons; first button auto-focused on load
- q and Ctrl+C route through ImgTagPlusApp.action_quit(); if server running, ExitConfirmScreen modal asks stop/leave/cancel
- "Server detected" notification shown at startup when web UI already active
- Command palette disabled (ENABLE_COMMAND_PALETTE = False)

## Concepts
- Textual TUI
- terminal UI
- server daemon management

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/docs/ARCHITECTURE.md`

_Importance: 2 · Confidence: 1_
