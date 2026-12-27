---
type: file_edit
title: Simplify server daemon calls in CLI
description: Removed ffsa and sandbox_dir parameters from start_server_daemon() and restart_server_daemon()
resource: agentmemory://observation/obs_mupupji7_85bfaf3f0237
tags: ["CLI argument handling", "daemon process management", "Python function signatures", "file_edit"]
timestamp: 2026-10-01T18:11:54.748000+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 4
confidence: 1
---
# Summary

The patch removed ffsa and sandbox_dir arguments from the start_server_daemon() and restart_server_daemon() calls in cli.py's server flag handling block, simplifying the invocations to parameterless calls. stop_server_daemon() was already called without arguments. The edit succeeded and passed linting.

## Facts
- Modified /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py
- start_server_daemon() now called with no arguments; previously accepted ffsa and sandbox_dir
- restart_server_daemon() now called with no arguments; previously accepted ffsa and sandbox_dir
- stop_server_daemon() unchanged (already parameterless)
- Patch applied successfully; lint status OK

## Concepts
- CLI argument handling
- daemon process management
- Python function signatures

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`

_Importance: 4 · Confidence: 1_
