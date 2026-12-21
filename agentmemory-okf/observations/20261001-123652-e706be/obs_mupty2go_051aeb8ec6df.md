---
type: Search
title: Sandbox and FFSA mode configuration search results
description: Searched imgtagplus codebase for sandbox/ffsa/full-file-system-access references
resource: agentmemory://observation/obs_mupty2go_051aeb8ec6df
tags: ["sandbox mode", "Full File Access (FFSA)", "server configuration", "CLI arguments", "search"]
timestamp: 2026-10-01T17:50:32.948156+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

A content search for sandbox/ffsa/full-file-system-access terms across the imgtagplus fork revealed how the application toggles between sandbox-restricted and full file access modes. The mode is controlled via ffsa boolean and sandbox_dir configuration, normalized and persisted by cli.py, consumed by tui.py for UI labels/bindings, passed as environment variables to the server daemon via start_server_daemon, and reflected in the frontend static/main.js.

## Facts
- Search matched 55 occurrences across tui.py, server.py, cli.py, static/main.js, and other files
- tui.py defines UI modes "Full File Access" (ffsa=True) and "Sandbox Access" (ffsa=False) with bindings 1 and 2
- cli.py normalizes server config with ffsa bool and sandbox_dir str|None, persisted to STATE_FILE as JSON
- start_server_daemon sets env IMGTAGPLUS_FFSA="1" when ffsa=True and IMGTAGPLUS_SANDBOX_DIR when sandbox_dir provided
- CLI exposes --full-file-system-access/--ffsa and --sandbox/--sandbox-dir arguments
- static/main.js references sandboxWarning element and checks data.sandbox flag
- server.py defaults sandbox config to False

## Concepts
- sandbox mode
- Full File Access (FFSA)
- server configuration
- CLI arguments

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/static/main.js`

_Importance: 5 · Confidence: 1_
