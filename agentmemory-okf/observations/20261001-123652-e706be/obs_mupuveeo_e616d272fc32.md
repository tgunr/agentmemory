---
type: file_edit
title: Simplified TUI server start callbacks into one method
description: imgtagplus/tui.py worker methods consolidated
resource: agentmemory://observation/obs_mupuveeo_e616d272fc32
tags: ["TUI worker callback", "server daemon startup", "refactoring", "file_edit"]
timestamp: 2026-10-01T18:16:28.077476+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

The TUI's two server-start worker callbacks were consolidated into a single `_do_start_server` method. It now starts the daemon without distinguishing sandbox versus full file access modes. This simplifies the TUI command path while preserving status refresh behavior.

## Facts
- Removed `_do_start_sandbox` and `_do_start_ffsa` methods from `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py`.
- Added `_do_start_server`, which calls `start_server_daemon()` without an `ffsa` argument.
- Notification text changed to "Starting server…".
- Patch applied successfully and lint status was ok.

## Concepts
- TUI worker callback
- server daemon startup
- refactoring

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py`

_Importance: 5 · Confidence: 1_
