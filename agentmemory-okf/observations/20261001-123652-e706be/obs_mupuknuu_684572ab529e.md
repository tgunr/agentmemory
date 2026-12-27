---
type: FileRead
title: Read server config persistence functions in cli.py
description: Lines 33-68 of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py
resource: agentmemory://observation/obs_mupuknuu_684572ab529e
tags: ["server config persistence", "JSON state file management", "CLI configuration", "fileread"]
timestamp: 2026-10-01T18:08:07.105674+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 4
confidence: 1
---
# Summary

Read the server configuration persistence module in cli.py. It defines four functions to load, save, normalize, and clear server mode state (ffsa flag and sandbox_dir) persisted as JSON in STATE_FILE. This reveals how the CLI persists and restores server settings across restarts.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py
- File is 461 lines, 16551 bytes; read returned lines 33-68
- _normalize_server_config(ffsa, sandbox_dir) returns a dict with ffsa (bool) and sandbox_dir (str or None)
- _load_server_config reads STATE_FILE as JSON, returns None if missing or invalid
- _save_server_config writes normalized config to STATE_FILE via json.dumps
- _clear_server_config deletes STATE_FILE if it exists

## Concepts
- server config persistence
- JSON state file management
- CLI configuration

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`

_Importance: 4 · Confidence: 1_
