---
type: CommandRun
title: Restarted mcp-agentmemory systemd user service
description: Stopped CLI, freed ports 3111/49134, enabled service via systemctl
resource: agentmemory://observation/obs_mxv0eja5_44778f8d968b
tags: ["systemd user service", "MCP agent memory", "service enable/start", "commandrun"]
timestamp: 2026-12-19T22:49:16.829941+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 6
confidence: 1
---
# Summary

The terminal command stopped the running agentmemory CLI, confirmed ports 3111 and 49134 were free, then enabled and started the mcp-agentmemory systemd user service. After an 8-second wait, the service reported as active and enabled, indicating a successful restart of the MCP agent memory service under user davec.

## Facts
- Terminal command completed with exit_code 0 and status ok after 83232ms
- Stopped existing agentmemory CLI via node dist/cli.mjs stop; ports 3111 and 49134 were free
- Created symlink '/home/davec/.config/systemd/user/default.target.wants/mcp-agentmemory.service' → '/home/davec/.config/systemd/user/mcp-agentmemory.service'
- systemctl --user is-active mcp-agentmemory returned active
- systemctl --user is-enabled mcp-agentmemory returned enabled
- Service runs as user davec with home /home/davec

## Concepts
- systemd user service
- MCP agent memory
- service enable/start

## Files
- `/home/davec/.config/systemd/user/mcp-agentmemory.service`
- `/opt/mcp/agentmemory/dist/cli.mjs`

_Importance: 6 · Confidence: 1_
