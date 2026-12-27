---
type: CommandRun
title: mcp-agentmemory service status check
description: Diagnostic check of agentmemory MCP/daemon systemd service and iii compose processes
resource: agentmemory://observation/obs_mxu6kmmz_d180138860d8
tags: ["agentmemory MCP daemon", "iii Worker Compose", "systemd user service", "service health check", "commandrun"]
timestamp: 2026-12-19T08:54:12.635267+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 5
confidence: 1
---
# Summary

A diagnostic command verified the startup state of the agentmemory MCP service and its underlying iii Worker Compose stack. The service was still transitioning to active (activating) shortly after launch, with compose daemon and http/state engine processes running and logging startup messages. This confirms the stack is coming up, though the systemd state had not yet flipped to active at check time.

## Facts
- systemctl --user status mcp-agentmemory.service shows Active: activating (start) since Sat 2026-12-19 02:52:39 CST, ~1m33s elapsed; Main PID 2460883, 264 tasks
- Service unit at /home/davec/.config/systemd/user/mcp-agentmemory.service is loaded and enabled; runs agentmemory MCP/daemon via iii Worker Compose with REST+MCP on :3111, viewer on :3113, engine on :49134
- Running processes: PID 2461045 iii compose --namespace agentmemory-3111 --up --file /home/davec/data/agentmemory/compose/worker-compose.yaml; PID 2461104 iii:e:agentmemory-3111 with engine-config.yaml under /home/davec/data/agentmemory/compose-state/compose-ebffed10/; PID 2461257 http package v0.22.8; PID 2461258 state package v0.22.22; PID 2465139 node dist/index.mjs
- Log tail from /opt/mcp/logs/agentmemory.log (excluding 'Waiting for iii-engine' lines) shows iii v0.25.1 at /home/davec/.agentmemory/bin/iii and "Compose daemon started (pid 2461045)"
- Command exit code 0, no error, duration 401ms (tool_call_id call_d295d7d846263f7b8b78260c)

## Concepts
- agentmemory MCP daemon
- iii Worker Compose
- systemd user service
- service health check

## Files
- `/home/davec/.config/systemd/user/mcp-agentmemory.service`
- `/home/davec/data/agentmemory/compose/worker-compose.yaml`
- `/home/davec/data/agentmemory/compose-state/compose-ebffed10/agentmemory-3111/engine-config.yaml`
- `/opt/mcp/logs/agentmemory.log`

_Importance: 5 · Confidence: 1_
