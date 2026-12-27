---
type: file_edit
title: Add explicit --port handling to set IMGTAGPLUS_PORT env var
description: cli.py server flag handling
resource: agentmemory://observation/obs_muoofiiv_ca3978f51976
tags: ["CLI argument parsing", "environment variable override", "server daemon startup", "file_edit"]
timestamp: 2026-09-30T22:28:23.044085+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 5
confidence: 1
---
# Summary

Added a guard in cli.py's main entry so an explicitly provided --port overrides the environment/default port by writing it to IMGTAGPLUS_PORT before server startup logic runs. This ensures both the daemon and its health check use the user-specified port.

## Facts
- File edited: /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/cli.py
- When args.port is not None, sets os.environ["IMGTAGPLUS_PORT"] = str(args.port)
- Placed before start_server handling so explicit --port wins over env/default for daemon and health check
- Patch applied successfully, lint ok

## Concepts
- CLI argument parsing
- environment variable override
- server daemon startup

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/cli.py`

_Importance: 5 · Confidence: 1_
