---
type: FileRead
title: Read cwd resolution functions in TUI gateway server
description: Read lines 2138-2177 of server.py showing _completion_cwd and _terminal_task_cwd
resource: agentmemory://observation/obs_msacfab6_6a77fa6843e1
tags: ["working directory resolution", "terminal backend local/SSH", "cwd fallback chain", "session cwd", "fileread"]
timestamp: 2026-08-01T12:24:05.869942+00:00
source: agentmemory
session_id: 20260801_070002_fbbb8f
importance: 5
confidence: 1
---
# Summary

Read two current-working-directory resolution functions from the TUI gateway server. _completion_cwd implements a multi-source fallback chain to determine the cwd for file completion, while _terminal_task_cwd distinguishes local terminal backends from non-local SSH backends whose paths may not exist on the host. This logic matters for ensuring terminal execution and file completion use the correct directory context across dashboard, TUI, and SSH session types.

## Facts
- Read 40 lines (offset 2138) from /Users/davec/.hermes/hermes-agent/tui_gateway/server.py; file has 13527 total lines and is 554711 bytes
- _completion_cwd resolves cwd via fallback chain: params cwd, session cwd, profile-configured cwd, launch-configured cwd, TERMINAL_CWD env var, os.getcwd()
- _terminal_task_cwd returns cwd for terminal_tool and handles local vs non-local (SSH) backends differently
- Non-local backend cwd paths (e.g., SSH /home/user/workspace) may not exist on the local macOS host but are still valid execution cwd
- When TERMINAL_ENV is unset, config terminal.backend is consulted as fallback for non-local cwd resolution

## Concepts
- working directory resolution
- terminal backend local/SSH
- cwd fallback chain
- session cwd

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 5 · Confidence: 1_
