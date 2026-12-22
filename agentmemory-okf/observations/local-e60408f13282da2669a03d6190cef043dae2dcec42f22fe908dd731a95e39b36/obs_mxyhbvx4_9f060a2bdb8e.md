---
type: CommandRun
title: Checked mcp-agentmemory service status and port 3111 listener
description: Verified agentmemory MCP daemon is running on port 3111 via systemd user service
resource: agentmemory://observation/obs_mxyhbvx4_9f060a2bdb8e
tags: ["systemd user service", "MCP/daemon", "agentmemory", "port 3111 listener", "commandrun"]
timestamp: 2026-12-22T09:06:25.240067+00:00
source: agentmemory
session_id: local-e60408f13282da2669a03d6190cef043dae2dcec42f22fe908dd731a95e39b36
importance: 5
confidence: 1
---
# Summary

Ran ss and systemctl to confirm the agentmemory MCP daemon is healthy and listening on port 3111. The systemd user service is active and managing multiple worker processes including REST/MCP, state, and engine components under the agentmemory-3111 compose namespace.

## Facts
- Port 3111 is LISTEN by process "http" pid=2060549 on 0.0.0.0
- mcp-agentmemory.service is active (exited), enabled, loaded from /home/davec/.config/systemd/user/mcp-agentmemory.service
- Service started 2026-12-19 16:49:08 CST, running ExecStart=/opt/mcp/agentmemory/start.sh
- Service description: agentmemory MCP/daemon (iii Worker Compose: REST+MCP :3111, viewer :3113, engine :49134)
- Memory usage 3.9G (peak 6.6G), CPU 11h 16min 10.916s, 286 tasks
- Child processes include state binary, http binary, and node dist/index.mjs under /home/davec/data/agentmemory/

## Concepts
- systemd user service
- MCP/daemon
- agentmemory
- port 3111 listener

## Files
- `/home/davec/.config/systemd/user/mcp-agentmemory.service`
- `/opt/mcp/agentmemory/start.sh`
- `/opt/mcp/agentmemory/README.md`
- `/home/davec/data/agentmemory/compose/worker-compose.yaml`

_Importance: 5 · Confidence: 1_
