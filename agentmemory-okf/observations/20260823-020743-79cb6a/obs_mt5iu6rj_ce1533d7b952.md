---
type: CommandRun
title: Hermes agent process and git state check
description: Terminal command listing running processes and git branch
resource: agentmemory://observation/obs_mt5iu6rj_ce1533d7b952
tags: ["process monitoring", "MCP watchdog", "git status", "Hermes agent", "commandrun"]
timestamp: 2026-08-23T08:04:29.285835+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 3
confidence: 1
---
# Summary

A terminal command checked for running Hermes agent processes and git state. The Electron desktop shell and three MCP stdio watchdog processes are active, while the backend Python and UI-TUI Node processes are not running. The git repository is on the tg-main branch with a clean working tree.

## Facts
- Electron shell running: PID 10297 at /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes
- Three MCP watchdog processes running (PIDs 5891-5893) using .venv python for standalone.mjs, comfyui-mcp, and basic-memory mcp servers
- No backend python process (bin/hermes) or ui-tui node process found running
- Git repository on branch tg-main with no uncommitted changes
- Working directory: /Users/davec/.hermes/hermes-agent

## Concepts
- process monitoring
- MCP watchdog
- git status
- Hermes agent

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes`
- `/Users/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py`
- `/Users/davec/.hermes/hermes-agent`

_Importance: 3 · Confidence: 1_
