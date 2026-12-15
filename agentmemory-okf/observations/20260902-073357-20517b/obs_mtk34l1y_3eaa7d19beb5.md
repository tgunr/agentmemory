---
type: CommandRun
title: Search for TERMINAL_CWD environment variable setters
description: Investigating how the terminal current working directory is managed
resource: agentmemory://observation/obs_mtk34l1y_3eaa7d19beb5
tags: ["environment variable management", "terminal current working directory", "TERMINAL_CWD", "commandrun"]
timestamp: 2026-09-02T12:41:14.131409+00:00
source: agentmemory
session_id: 20260902_073357_20517b
importance: 5
confidence: 0.9
---
# Summary

The command searched the hermes-agent codebase to identify modules responsible for setting the TERMINAL_CWD environment variable. This identifies the specific locations in the CLI mixin and the TUI gateway server where the working directory state is updated.

## Facts
- os.environ["TERMINAL_CWD"] is set in hermes_cli/cli_commands_mixin.py at line 1368 using wt_info["path"]
- os.environ["TERMINAL_CWD"] is set in tui_gateway/server.py at line 14420 using cwd

## Concepts
- environment variable management
- terminal current working directory
- TERMINAL_CWD

## Files
- `~/.hermes/hermes-agent/hermes_cli/cli_commands_mixin.py`
- `~/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 5 · Confidence: 0.9_
