---
type: CommandRun
title: MCP server processes and Hermes desktop config inspection
description: Listed running MCP servers and began checking Hermes.app open files for HERMES_HOME/config.yaml
resource: agentmemory://observation/obs_mtf3i8be_8fa56a0dddd1
tags: ["MCP servers", "process watchdog", "Hermes desktop app", "MCP サーバー", "commandrun"]
timestamp: 2026-08-30T00:52:59.924877+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to enumerate MCP server processes and inspect the Hermes desktop app's configuration files. The output shows numerous MCP servers managed by python watchdog scripts under two parent PIDs, covering local agent memory, Homebrew, Redmine, Apple, browser tools, Docmost, macOS system, sequential thinking, desktop commander, Context7, and Brave Search. The second half checking HERMES_HOME and Hermes.app open files was truncated before completion.

## Facts
- Multiple mcp_stdio_watchdog.py watchdog processes running under PPIDs 1627 and 8382, spawning various MCP servers
- MCP servers observed: agentmemory (standalone.mjs), homebrew brew mcp-server, redmine-mcp-server (@onozaty), imcp-server, apple-mcp (@dhravya), browser-tools-mcp, docmost-mcp, server-macos, sequential-thinking, desktop-commander, context7-mcp (@upstash), brave-search
- Watchdog python interpreters located at /Users/davec/.hermes/hermes-agent/venv/bin/python and /Users/davec/.pyenv/versions/3.13.2/bin/python3.13
- Hermes desktop app process identified via pgrep -f "Hermes.app/Contents/MacOS/Hermes"; lsof check for develop/config.yaml was truncated in output

## Concepts
- MCP servers
- process watchdog
- Hermes desktop app
- MCP サーバー

## Files
- `/Users/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py`
- `/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs`
- `/Applications/Hermes.app/Contents/MacOS/Hermes`

_Importance: 5 · Confidence: 1_
