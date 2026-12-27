---
type: CommandRun
title: Checked hermes-dashboard.service status via SSH
description: ssh pve.local systemctl --user status hermes-dashboard.service
resource: agentmemory://observation/obs_mtkaw06e_c8af497dc721
tags: ["systemd user service", "MCP servers", "mcp_stdio_watchdog", "SSH remote command execution", "commandrun"]
timestamp: 2026-09-02T16:18:30.756393+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 3
confidence: 1
---
# Summary

Ran a remote systemctl status check on pve.local for the hermes-dashboard.user service. The output revealed a process tree where a Python watchdog manages five MCP servers (desktop-commander, context7, redmine, brave-search, sequential-thinking), launched through npx/npm exec. This confirms the dashboard service is active and supervising MCP tooling for the agent environment.

## Facts
- Connected to pve.local via SSH and queried user systemd service hermes-dashboard.service
- Service runs mcp_stdio_watchdog.py from /home/davec/.hermes/hermes-agent/tools/ managing multiple MCP server processes
- MCP servers observed: @wonderwhy-er/desktop-commander, @upstash/context7-mcp@latest, @onozaty/redmine-mcp-server, @modelcontextprotocol/server-brave-search, @modelcontextprotocol/server-sequential-thinking
- Processes spawned via /usr/bin/npx -y and npm exec, with node binaries from /home/davec/.npm/_npx/ cache directories
- Command completed with exit code 0 and no error output

## Concepts
- systemd user service
- MCP servers
- mcp_stdio_watchdog
- SSH remote command execution

## Files
- `/home/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py`

_Importance: 3 · Confidence: 1_
