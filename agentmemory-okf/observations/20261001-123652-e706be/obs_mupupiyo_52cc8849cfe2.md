---
type: file_edit
title: Simplified Web UI menu in cli.py
description: Patch removed server config display and merged start-server options
resource: agentmemory://observation/obs_mupupiyo_52cc8849cfe2
tags: ["CLI menu simplification", "server config removal", "file_edit"]
timestamp: 2026-10-01T18:11:54.045410+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

A patch simplified the Web UI status section and main menu in cli.py by dropping the server config mode/sandbox display and collapsing the two start-server menu entries into a single generic option. The edit passed lint checks.

## Facts
- Patch applied successfully to /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py
- Removed server_config loading, mode label, and sandbox directory print logic under is_running
- Merged "[1] Start Web UI Server (Sandbox Access)" and "[2] Start Web UI Server (Full File Access)" into "[1] Start Web UI Server"
- Lint status: ok

## Concepts
- CLI menu simplification
- server config removal

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`

_Importance: 5 · Confidence: 1_
