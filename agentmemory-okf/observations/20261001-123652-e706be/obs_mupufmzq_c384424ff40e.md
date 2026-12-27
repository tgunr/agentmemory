---
type: CommandRun
title: Searched for sandbox/ffsa residuals across imgtagplus codebase
description: grep for sandbox|ffsa|_assert in server.py, cli.py, tui.py, static/, docs, tests/
resource: agentmemory://observation/obs_mupufmzq_c384424ff40e
tags: ["FFSA (Full File System Access) mode", "sandbox mode", "server daemon management", "CLI configuration", "TUI UI bindings", "commandrun"]
timestamp: 2026-10-01T18:04:12.706747+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

A terminal command searched the imgtagplus-fork codebase for residual references to sandbox and ffsa (Full File System Access) functionality. The search found extensive usage across server.py, cli.py, tui.py, and static assets, indicating the sandbox/ffsa feature is deeply integrated rather than residual. The output was truncated before showing docs/build and tests results.

## Facts
- Working directory: /Users/davec/Desktop/DXF/imgtagplus-fork
- server.py line 241: "sandbox": False
- cli.py has _normalize_server_config(ffsa, sandbox_dir), _save_server_config, start_server_daemon, restart_server_daemon
- cli.py CLI args: --ffsa, --sandbox, --sandbox-dir with help text about sandbox mode
- cli.py lines 126-129 set IMGTAGPLUS_FFSA and IMGTAGPLUS_SANDBOX_DIR env vars
- tui.py has action_start_sandbox, action_start_ffsa, _do_start_sandbox, _do_start_ffsa methods with UI buttons
- static/index.html line 553 has sandbox-warning element; line 560 describes sandbox mode restriction
- static/main.js line 69 references sandboxWarning element; line 899-900 shows warning when data.sandbox is true
- Output truncated after static residuals; docs/build and tests results not fully shown

## Concepts
- FFSA (Full File System Access) mode
- sandbox mode
- server daemon management
- CLI configuration
- TUI UI bindings

## Files
- `imgtagplus/server.py`
- `imgtagplus/cli.py`
- `imgtagplus/tui.py`
- `imgtagplus/static/index.html`
- `imgtagplus/static/main.js`

_Importance: 5 · Confidence: 1_
