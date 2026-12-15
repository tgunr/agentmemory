---
type: CommandRun
title: Inspect Hermes and Gateway Processes
description: Analyzing process hierarchy and supervisor status
resource: agentmemory://observation/obs_mtf2mmjk_3d99cde46a36
tags: ["process hierarchy", "MCP (Model Context Protocol)", "process supervision", "stdio watchdog", "hermes_cli", "commandrun"]
timestamp: 2026-08-30T00:28:25.372279+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 5
confidence: 1
---
# Summary

The user executed a process inspection to understand the relationship between the Hermes gateway, the MCP watchdog, and the desktop application. This reveals a hierarchical structure where the gateway supervises various MCP server processes via a watchdog script.

## Facts
- PID 18215 is running `hermes_cli.main gateway run --replace --external-supervisor`
- PID 18215 is the parent of multiple `mcp_stdio_watchdog.py` instances
- The gateway process is managed via a Python-based CLI in a `.hermes` virtual environment
- Hermes Desktop app is running as PID 28714
- Multiple MCP servers (Brave Search, Sequential Thinking, etc.) are being watched by the watchdog

## Concepts
- process hierarchy
- MCP (Model Context Protocol)
- process supervision
- stdio watchdog
- hermes_cli

## Files
- `/Users/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py`
- `/Users/davec/.hermes/hermes-agent/.venv/bin/python`

_Importance: 5 · Confidence: 1_
