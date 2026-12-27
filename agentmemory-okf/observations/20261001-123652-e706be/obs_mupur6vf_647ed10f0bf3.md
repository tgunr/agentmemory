---
type: CommandRun
title: Sandbox and FFSA access mode references across codebase
description: grep for sandbox|ffsa|full_file|_server_config|STATE_FILE in imgtagplus-fork
resource: agentmemory://observation/obs_mupur6vf_647ed10f0bf3
tags: ["sandbox mode", "full file access", "ffsa", "server config state", "STATE_FILE", "commandrun"]
timestamp: 2026-10-01T18:13:11.684209+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

A grep across the imgtagplus-fork codebase revealed how sandbox and full file access (FFSA) modes are implemented. The TUI provides buttons and key bindings to start the server in either mode, calling start_server_daemon with ffsa=True or ffsa=False. Server configuration state (ffsa, sandbox_dir) is persisted via STATE_FILE (imgtagplus.json), tested in tests/test_cli.py, while the frontend shows a sandbox warning when sandbox mode is active.

## Facts
- cli.py only matched "import json" on line 6; no sandbox/ffsa/STATE_FILE references found there
- tui.py line 94-95 displays "Full File Access" vs "Sandbox Access" based on cfg.get("ffsa") and cfg.get("sandbox_dir")
- tui.py defines key bindings "1" for start_sandbox and "2" for start_ffsa, with buttons for both modes
- tui.py _do_start_sandbox calls start_server_daemon(ffsa=False); _do_start_ffsa calls start_server_daemon(ffsa=True)
- static/main.js toggles sandbox-warning visibility based on data.sandbox (lines 899-902)
- static/index.html line 553-560 contains sandbox-warning element describing restricted workspace access
- tests/test_cli.py monkeypatches cli.STATE_FILE, writes {"ffsa": false, "sandbox_dir": null}, and asserts IMGTAGPLUS_FFSA env var equals "1"
- tests/test_cli.py verifies _load_server_config returns {"ffsa": True, "sandbox_dir": None} and tests restart_server_daemon with custom sandbox_dir
- tests/test_server_browse.py tests that browse rejects paths outside the sandbox root

## Concepts
- sandbox mode
- full file access
- ffsa
- server config state
- STATE_FILE

## Files
- `imgtagplus/cli.py`
- `imgtagplus/tui.py`
- `imgtagplus/static/main.js`
- `imgtagplus/static/index.html`
- `tests/test_cli.py`
- `tests/test_server_browse.py`

_Importance: 5 · Confidence: 1_
