---
type: CommandRun
title: Checked for running Hermes app processes on macOS
description: Used ps/grep to inspect Hermes-related processes
resource: agentmemory://observation/obs_mtd9swav_f17f02f8a942
tags: ["process inspection", "MCP server watchdog", "hermes-webui", "mcp_stdio_watchdog.py", "commandrun"]
timestamp: 2026-08-28T18:13:42.916758+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

Ran a terminal command to check for running Hermes application processes on macOS. No MacOS/Hermes binary processes were found, but several mcp_stdio_watchdog.py processes are active managing various MCP servers under two parent processes (PIDs 4174 and 8083), plus a hermes-webui server.py process at PID 1292. This reveals the Hermes system runs primarily through MCP server watchdogs rather than a standalone macOS app binary.

## Facts
- Command searched for processes matching "MacOS/Hermes" and any process containing "Hermes"
- No MacOS/Hermes app processes were found running
- Multiple mcp_stdio_watchdog.py processes found under parent PIDs 4174 and 8083
- Watchdog processes manage MCP servers including standalone.mjs, desktop-commander, context7-mcp, brave-search, apple-mcp, server-macos, sequential-thinking, imcp-server, docmost-mcp, browser-tools-mcp, redmine-mcp-server, and brew mcp-server
- PID 1292 is hermes-webui/server.py running in /Users/davec/.venv
- Watchdog processes use Python 3.13 from miniconda at /opt/homebrew/Caskroom/miniconda/base/bin/python3.13

## Concepts
- process inspection
- MCP server watchdog
- hermes-webui
- mcp_stdio_watchdog.py

## Files
- `/Users/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py`
- `/Users/davec/hermes-webui/server.py`
- `/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs`

_Importance: 4 · Confidence: 1_
