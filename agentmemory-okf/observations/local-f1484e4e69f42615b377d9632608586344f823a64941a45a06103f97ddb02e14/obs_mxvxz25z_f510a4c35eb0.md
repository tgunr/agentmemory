---
type: CommandRun
title: Checked mcp-agentmemory systemd service status on remote host 10.1.2.1
description: SSH BatchMode query for user 501 (davec), service state, CGroup tree, and user units
resource: agentmemory://observation/obs_mxvxz25z_f510a4c35eb0
tags: ["systemd user service", "MCP daemon", "SSH remote execution", "agentmemory", "Docker Compose", "commandrun"]
timestamp: 2026-12-20T14:29:01.750297+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

Ran a Python snippet over SSH to inspect the mcp-agentmemory user systemd service on host 10.1.2.1. The service is running as an exited-but-active Type=oneshot-like daemon managing Docker Compose worker, engine, and node processes for the agentmemory MCP service on ports 3111/3113/49134, consuming ~2.5G RAM. Also enumerated the user's systemd unit directory, revealing related services such as hermes-dashboard.service.

## Facts
- Connected via SSH to 10.1.2.1 as user davec (uid=501) with BatchMode=yes
- /run/user/ contains directories 0 and 501; XDG_RUNTIME_DIR=/run/user/501
- mcp-agentmemory.service is loaded from /home/davec/.config/systemd/user/mcp-agentmemory.service, enabled, preset enabled
- Service active (exited) since Sat 2026-12-19 16:49:08 CST (~15h ago), Main PID 2059571 exited status=0/SUCCESS
- Service description: agentmemory MCP/daemon (iii Worker Compose: REST+MCP :3111, viewer :3113, engine :49134)
- Memory: 2.5G current, 3.9G peak; CPU: 2h 24min 1.362s; Tasks: 285
- CGroup includes compose worker on port 3111, engine config, state binary, http binary, and /usr/bin/node dist/index.mjs
- User systemd config directory lists apple-music-add-all, ddupdate, design-journal, hermes-dashboard, and other units

## Concepts
- systemd user service
- MCP daemon
- SSH remote execution
- agentmemory
- Docker Compose

## Files
- `/home/davec/.config/systemd/user/mcp-agentmemory.service`
- `/home/davec/.config/systemd/user/hermes-dashboard.service`
- `/opt/mcp/agentmemory/start.sh`
- `/opt/mcp/agentmemory/README.md`
- `/usr/bin/node dist/index.mjs`

_Importance: 5 · Confidence: 1_
