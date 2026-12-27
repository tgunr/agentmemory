---
type: CommandRun
title: systemctl status mcp-agentmemory.service
description: Checked systemd user service status for agentmemory MCP daemon
resource: agentmemory://observation/obs_my2rncyb_862b1fdc44ee
tags: ["systemd user service", "MCP daemon", "iii compose", "node.js process", "agentmemory", "commandrun"]
timestamp: 2026-12-25T09:06:21.395582+00:00
source: agentmemory
session_id: local-916a51387585184cdb36515206879e759d13b81b3a7eb511f5edd0b5b993c047
importance: 5
confidence: 1
---
# Summary

Ran systemctl --user status mcp-agentmemory.service to inspect the agentmemory MCP daemon. The service is active and has been running for 5 days, orchestrating an iii compose stack (REST, viewer, engine components) plus a node.js process, consuming about 6.2GB memory.

## Facts
- Service mcp-agentmemory.service is active (exited) since Sat 2026-12-19 16:49:08 CST, running for 5 days
- Unit file loaded from /home/davec/.config/systemd/user/mcp-agentmemory.service, enabled; preset: enabled
- ExecStart is /opt/mcp/agentmemory/start.sh, docs at /opt/mcp/agentmemory/README.md
- Service runs agentmemory MCP/daemon: REST on :3111, viewer :3113, engine :49134
- Uses iii compose namespace agentmemory-3111 with /home/davec/data/agentmemory/compose/worker-compose.yaml
- Engine config at /home/davec/data/agentmemory/compose-state/compose-ebffed10/agentmemory-3111/engine-config.yaml
- Main process is /usr/bin/node dist/index.mjs (PID 2129944), spawned via sh -c
- Memory: 6.2G (peak 7.2G), CPU: 1d 3h 23min, Tasks: 285

## Concepts
- systemd user service
- MCP daemon
- iii compose
- node.js process
- agentmemory

## Files
- `/home/davec/.config/systemd/user/mcp-agentmemory.service`
- `/opt/mcp/agentmemory/start.sh`
- `/opt/mcp/agentmemory/README.md`
- `/home/davec/data/agentmemory/compose/worker-compose.yaml`
- `/home/davec/data/agentmemory/compose-state/compose-ebffed10/agentmemory-3111/engine-config.yaml`

_Importance: 5 · Confidence: 1_
