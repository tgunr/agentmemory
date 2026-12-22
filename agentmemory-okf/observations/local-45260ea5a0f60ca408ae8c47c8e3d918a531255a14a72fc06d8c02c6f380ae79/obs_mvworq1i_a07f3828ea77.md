---
type: CommandRun
title: Python import of tui_gateway.server fails due to missing dotenv module
description: Diagnostic command run from /tmp using python-3.14.9 with hermes-agent path
resource: agentmemory://observation/obs_mvworq1i_a07f3828ea77
tags: ["Python module import chain", "missing dependency", "dotenv module", "tui_gateway.server", "commandrun"]
timestamp: 2026-10-31T17:39:44.401145+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 5
confidence: 1
---
# Summary

A diagnostic Python command was run to inspect cwd/workspace methods in the Hermes TUI gateway server module. The import failed because the dotenv dependency is not installed in the target Python environment, causing ModuleNotFoundError. The pipeline exit code masked the failure, so the command should be re-run without piping to confirm the real exit code.

## Facts
- Command attempted to import tui_gateway.server to list cwd/workspace methods
- Import chain: tui_gateway.server (line 33) -> hermes_cli.env_loader (line 17) -> dotenv module
- ModuleNotFoundError: No module named 'dotenv'
- Python interpreter: /Users/davec/.hermes/tools/python-3.14.9*/bin/python3
- Hermes agent path: /Users/davec/.hermes/hermes-agent, HERMES_HOME=/Users/davec/.hermes
- exit_code 0 was from the tail pipe, not the Python command; actual run FAILED

## Concepts
- Python module import chain
- missing dependency
- dotenv module
- tui_gateway.server

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/env_loader.py`

_Importance: 5 · Confidence: 1_
