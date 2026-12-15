---
type: discovery
title: Inspect TUI Gateway implementation details
description: Analyzing methods_tools.py and server.py for RPC and command dispatch logic
resource: agentmemory://observation/obs_mu6xa26k_1466480edde5
tags: ["JSON-RPC", "RPC dispatching", "command resolution", "Python module loading", "discovery"]
timestamp: 2026-09-18T12:16:13.960011+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 5
confidence: 1
---
# Summary

The user executed a shell command to inspect specific lines of `methods_tools.py` and grep for key utility function definitions across the gateway files. This was done to understand how command execution, configuration loading, and RPC error handling are implemented in the TUI gateway.

## Facts
- The agent uses `hermes_cli.main` via `_captured_exec` for executing commands.
- The `command.resolve` RPC method (code 5012) uses `_tools_mod` to look up commands in `hermes_cli.commands`.
- `_dispatch_quick` uses `_load_cfg()` to check for quick command configurations.
- Core utility functions like `_ok`, `_err`, `_joined_output`, and `_load_cfg` are distributed across `methods_tools.py` and `server.py`.

## Concepts
- JSON-RPC
- RPC dispatching
- command resolution
- Python module loading

## Files
- `~/.hermes/hermes-agent/tui_gateway/methods_tools.py`
- `~/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 5 · Confidence: 1_
