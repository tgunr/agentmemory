---
type: CommandRun
title: Checked mcp-agentmemory systemd service and port 3111
description: systemctl status output confirms active service on port 3111
resource: agentmemory://observation/obs_my473mtd_ace92c7473e6
tags: ["systemd user service", "iii compose worker", "port 3111", "MCP agent memory", "commandrun"]
timestamp: 2026-12-26T09:06:41.089391+00:00
source: agentmemory
session_id: local-1f60989b304c3767ac6579ae8adc700c59ec15022f387e31db6ff529a71bc359
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to check systemctl status of mcp-agentmemory.service and verify port 3111 is listening. The service is active and healthy, running an iii Worker Compose stack with REST+MCP on port 3111, viewer on 3113, and engine on 49134. Port 3111 confirmed listening via http process.

## Facts
- mcp-agentmemory.service is active (exited) since 2026-12-19 16:49:08 CST, running for 6 days
- Service loaded from /home/davec/.config/systemd/user/mcp-agentmemory.service, enabled and preset enabled
- ExecStart is /opt/mcp/agentmemory/start.sh with exit code 0/SUCCESS
- Memory usage 3.8G (peak 7.3G), CPU 1d 9h 24min 9.513s, 285 tasks
- Port 3111 is listening on 0.0.0.0:3111 by http process pid 2060549
- CGroup runs under user.slice/user-501.slice including iii:e engine, state, http, and node dist/index.mjs

## Concepts
- systemd user service
- iii compose worker
- port 3111
- MCP agent memory

## Files
- `/home/davec/.config/systemd/user/mcp-agentmemory.service`
- `/opt/mcp/agentmemory/start.sh`
- `/home/davec/data/agentmemory/compose/worker-compose.yaml`

_Importance: 5 · Confidence: 1_
