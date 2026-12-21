---
type: CommandRun
title: Listed running Hermes agent processes
description: ps aux filtered for hermes on macOS
resource: agentmemory://observation/obs_mt4gokm2_b0d2c1794ca7
tags: ["process inspection", "Hermes agent processes", "CLI server", "MCP watchdog", "proceso hermes", "commandrun"]
timestamp: 2026-08-22T14:16:22.867804+00:00
source: agentmemory
session_id: 20260822_091420_0f58d0
importance: 5
confidence: 1
---
# Summary

A process inspection command revealed the Hermes agent stack running locally, including the Electron desktop app, helper processes, multiple Python CLI servers with different profiles (ai, cc, develop), and MCP stdio watchdogs for various servers. This shows the live architecture of the Hermes agent with its subprocesses and service boundaries.

## Facts
- Command: ps aux | grep -i hermes | grep -v grep | head -15
- User: davec on macOS (darwin arm64)
- Hermes desktop Electron app running at /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app
- Hermes Helper renderer and GPU processes active
- Python CLI servers running via hermes_cli.main serve with profiles: ai, cc, develop, and default
- CLI servers bind to 127.0.0.1 with port 0 (ephemeral)
- MCP stdio watchdogs running for mcp-atlassian, desktop-commander, and server-macos
- Virtual environment at /Users/davec/.hermes/hermes-agent/venv/bin/python

## Concepts
- process inspection
- Hermes agent processes
- CLI server
- MCP watchdog
- proceso hermes

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app`
- `/Users/davec/.hermes/hermes-agent/venv/bin/python`
- `/Users/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py`

_Importance: 5 · Confidence: 1_
