---
type: Search
title: Sandbox mode implementation discovered across codebase
description: Searched for sandbox|SANDBOX in imgtagplus-fork; 49 matches across 5+ files
resource: agentmemory://observation/obs_mupth1dc_b86ddb7f62a6
tags: ["sandbox mode", "path traversal protection", "IMGTAGPLUS_SANDBOX_DIR", "modo aislado", "search"]
timestamp: 2026-10-01T17:37:18.379377+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 7
confidence: 1
---
# Summary

A content search for sandbox references revealed the sandbox mode architecture spanning server path enforcement, CLI configuration, TUI launch action, and frontend warning UI. The server enforces sandbox boundaries via SANDBOX_ROOT and _assert_sandbox, returning 403 for out-of-sandbox paths. This is central to the application's security model for file browsing restriction.

## Facts
- 49 total matches for pattern sandbox|SANDBOX in content search
- server.py defines SANDBOX_ROOT from IMGTAGPLUS_SANDBOX_DIR env var, defaulting to ./sandbox relative to the package
- server.py _assert_sandbox() resolves paths relative to SANDBOX_ROOT and raises HTTPException 403 for paths outside the sandbox
- cli.py exposes --sandbox flag and --sandbox-dir argument (default None, help says default: ./sandbox)
- cli.py start_server_daemon sets IMGTAGPLUS_SANDBOX_DIR env var and persists sandbox_dir to STATE_FILE config
- tui.py has Binding "1" for start_sandbox and _do_start_sandbox worker to launch the server
- static/main.js toggles sandbox-warning element visibility based on data.sandbox from server
- static/index.html contains sandbox-warning element with text about restricted workspace sandbox directory access

## Concepts
- sandbox mode
- path traversal protection
- IMGTAGPLUS_SANDBOX_DIR
- modo aislado

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/static/main.js`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/static/index.html`

_Importance: 7 · Confidence: 1_
