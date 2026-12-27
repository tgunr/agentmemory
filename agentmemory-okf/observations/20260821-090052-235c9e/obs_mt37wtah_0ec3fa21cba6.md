---
type: CommandRun
title: Listed running hermes agent and MCP watchdog processes
description: Terminal: ps aux | grep -E "python.*hermes|slas_worker" | grep -v grep
resource: agentmemory://observation/obs_mt37wtah_0ec3fa21cba6
tags: ["process inspection", "MCP stdio watchdog", "hermes agent", "commandrun"]
timestamp: 2026-08-21T17:23:04.646505+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

A process listing revealed the hermes agent (PID 46922) serving on localhost port 0, supervised by multiple mcp_stdio_watchdog.py child processes that launch various MCP servers. This shows the agent's MCP infrastructure is active with numerous tool servers running under the main hermes CLI process.

## Facts
- Command executed: ps aux | grep -E "python.*hermes|slas_worker" | grep -v grep
- Main process PID 46922: /Users/davec/.hermes/hermes-agent/venv/bin/python -m hermes_cli.main serve --host 127.0.0.1 --port 0
- Multiple child processes run mcp_stdio_watchdog.py --ppid 46922 -- with various MCP server targets
- MCP servers include: docmost-mcp, zen-mcp-server, apple-mcp, comfyui-mcp, browser-tools-mcp, agentmemory, mcp-atlassian==0.11.12, mcp-server-git==0.5.0, desktop-commander, server-puppeteer, server-brave-search, server-macos, context7-mcp
- All processes use venv python at /Users/davec/.hermes/hermes-agent/venv/bin/python and user davec

## Concepts
- process inspection
- MCP stdio watchdog
- hermes agent

## Files
- `/Users/davec/.hermes/hermes-agent/venv/bin/python`
- `/Users/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py`

_Importance: 5 · Confidence: 1_
