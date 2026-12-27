---
type: file_edit
title: Simplified Web UI server buttons in TUI action panel
description: Replaced two start options with a single Start Web UI Server button
resource: agentmemory://observation/obs_muput8t0_cccc186bb1ad
tags: ["Textual TUI", "button simplification", "Web UI server control", "file_edit"]
timestamp: 2026-10-01T18:14:47.505044+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

Consolidated two Web UI start buttons (Sandbox Access and Full File Access) into one unified "Start Web UI Server" button in the Textual TUI action panel. This simplifies the UI by removing the access-level distinction while keeping the stop button intact. The patch was applied successfully and passed linting.

## Facts
- Removed "Start Web UI  (Sandbox Access)" button (id=btn-action-1)
- Removed "Start Web UI  (Full File Access)" button (id=btn-action-2)
- Added single "Start Web UI Server" button (id=btn-action-1)
- Kept "Stop Web UI Server" button (id=btn-action-3)
- Edit applied to /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py
- Lint check passed with status ok

## Concepts
- Textual TUI
- button simplification
- Web UI server control

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py`

_Importance: 5 · Confidence: 1_
