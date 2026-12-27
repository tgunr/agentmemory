---
type: FileRead
title: Read import section of tui.py
description: Lines 36-45 of imgtagplus TUI module
resource: agentmemory://observation/obs_mupus3ae_654fca408024
tags: ["Python imports", "TUI (Text User Interface)", "server daemon management", "fileread"]
timestamp: 2026-10-01T18:13:53.699687+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 2
confidence: 1
---
# Summary

Read the top portion of tui.py to understand its dependencies. The file imports version info, server daemon management functions from cli, and available models from profiler, indicating this TUI module controls server lifecycle operations.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py
- Total lines: 491; file size: 19656 bytes; truncated at line 45
- Read lines 36-45 showing imports from imgtagplus.__version__, imgtagplus.cli, and imgtagplus.profiler
- Imported cli functions: _get_server_pid, _is_process_running, _load_server_config, restart_server_daemon, start_server_daemon, stop_server_daemon
- Imported profiler: AVAILABLE_MODELS

## Concepts
- Python imports
- TUI (Text User Interface)
- server daemon management

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py`

_Importance: 2 · Confidence: 1_
