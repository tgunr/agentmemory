---
type: CommandRun
title: Inspected Hermes gateway process tree and MCP watchdogs
description: Terminal process/port inspection for pid 5856 and hermes-related processes
resource: agentmemory://observation/obs_mt5ius8l_82ca8e428a67
tags: ["proceso y árbol de procesos", "MCP (Model Context Protocol) watchdog", "Hermes gateway / hermes-agent", "stdio-wrapped MCP servers", "commandrun"]
timestamp: 2026-08-23T08:04:58.094436+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to identify PID 5856 (parent of mcp watchdogs) and list all hermes-related processes and listening ports. The output confirmed 5856 is the Hermes gateway process supervised by a stderr_timestamp wrapper (5844), with numerous mcp_stdio_watchdog children managing individual MCP servers. This reveals the Hermes agent architecture: a gateway process supervising stdio-wrapped MCP servers plus a separate web UI process.

## Facts
- PID 5856 is the Hermes gateway: python -m hermes_cli.main gateway run --replace --external-supervisor, running in /Users/davec/.hermes/hermes-agent/.venv
- PID 5844 is the parent of 5856, a stderr_timestamp wrapper logging to /Users/davec/.hermes/logs/gateway.error.log
- Multiple mcp_stdio_watchdog.py processes (PIDs 5891+) are children of 5856, each wrapping an MCP server command
- Watched MCP servers include standalone.mjs, comfyui-mcp, basic-memory mcp, apple-mcp, browser-tools-mcp, imcp-server, docmost-mcp, zen-mcp-server, context7-mcp, and server-macos
- Hermes web UI runs as PID 1292: /Users/davec/hermes-webui/server.py
- User is davec on macOS; processes use hermes-agent venv and hermes node bin

## Concepts
- proceso y árbol de procesos
- MCP (Model Context Protocol) watchdog
- Hermes gateway / hermes-agent
- stdio-wrapped MCP servers

## Files
- `/Users/davec/.hermes/hermes-agent/.venv/bin/python`
- `/Users/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py`
- `/Users/davec/hermes-webui/server.py`
- `/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs`

_Importance: 5 · Confidence: 1_
