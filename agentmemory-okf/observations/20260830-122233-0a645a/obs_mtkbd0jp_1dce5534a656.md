---
type: CommandRun
title: Checked hermes-dashboard service status via SSH on pve.local
description: Ran systemctl --user status hermes-dashboard.service over SSH
resource: agentmemory://observation/obs_mtkbd0jp_1dce5534a656
tags: ["systemd user service", "Model Context Protocol (MCP) servers", "mcp_stdio_watchdog", "hermes-agent", "SSH remote command execution", "commandrun"]
timestamp: 2026-09-02T16:31:44.386473+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

A terminal command was executed over SSH to pve.local to inspect the hermes-dashboard user service. The returned output shows a systemd process tree of mcp_stdio_watchdog.py instances supervising multiple Model Context Protocol servers launched via npx/npm, indicating the hermes-agent environment is actively running several MCP integrations.

## Facts
- Command: ssh pve.local 'systemctl --user status hermes-dashboard.service --no-pager 2>&1 | tail -20'
- Exit code: 0, no error reported
- Output displays process tree of hermes-agent MCP watchdogs under user davec
- Managed MCP servers include redmine-mcp-server, server-sequential-thinking, context7-mcp, server-brave-search, desktop-commander
- Watchdog script path: /home/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py
- Python interpreter: /home/davec/.hermes/hermes-agent/venv/bin/python3

## Concepts
- systemd user service
- Model Context Protocol (MCP) servers
- mcp_stdio_watchdog
- hermes-agent
- SSH remote command execution

## Files
- `/home/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py`
- `/home/davec/.hermes/hermes-agent/venv/bin/python3`

_Importance: 4 · Confidence: 1_
