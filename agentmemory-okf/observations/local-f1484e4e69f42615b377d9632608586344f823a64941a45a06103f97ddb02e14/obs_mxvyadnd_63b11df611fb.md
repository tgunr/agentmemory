---
type: decision
title: AgentMemory consolidated to single pve instance via SSH tunnel
description: skill_manage patch applied to agentmemory-hermes-integration
resource: agentmemory://observation/obs_mxvyadnd_63b11df611fb
tags: ["AgentMemory single-instance consolidation", "SSH tunnel LaunchAgent", "MCP server configuration", "decision"]
timestamp: 2026-12-20T14:37:49.849032+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 8
confidence: 1
---
# Summary

A skill_manage patch added a consolidation section documenting the move of AgentMemory from the mini's local iii engine to a single pve server instance (10.1.2.1:3111). The mini now reaches pve through a persistent ssh tunnel LaunchAgent because the Hermes native provider rejects remote http URLs. Configuration files, wrapper scripts, and data import (27 sessions, 392 observations) were updated before the cutover.

## Facts
- Tool skill_manage patched skill "agentmemory-hermes-integration" successfully
- AgentMemory now runs as single instance on pve (10.1.2.1:3111, viewer :3113) via systemd unit mcp-agentmemory.service
- mini's local iii engine retired; old LaunchAgent com.github.agentmemory stays disabled
- mini accesses pve via ssh tunnel LaunchAgent com.davec.agentmemory-tunnel (KeepAlive) forwarding ports 3111 and 3113
- Hermes provider _validate_url allows only https remote or http loopback, necessitating the tunnel
- Data migrated pre-switch: 27 sessions / 392 observations imported to pve with strategy "skip"
- Patched configs: ~/.hermes/config.yaml, ~/.hermes/profiles/*/config.yaml, agentmemory-wrapper.sh, mirror-okf.sh
- Post-outage checks include launchctl print, lsof on 3111, curl /agentmemory/livez, pgrep for iii
- Mini's old store remains frozen at /Users/davec/data/agentmemory/data

## Concepts
- AgentMemory single-instance consolidation
- SSH tunnel LaunchAgent
- MCP server configuration

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/*/config.yaml`
- `/Volumes/AI/agentmemory/dist/standalone.mjs`
- `/Volumes/AI/agentmemory-hooks/agentmemory-wrapper.sh`
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`
- `~/Library/LaunchAgents/com.davec.agentmemory-tunnel.plist`
- `/opt/mcp/agentmemory/start.sh`
- `/home/davec/data/agentmemory`
- `/Users/davec/data/agentmemory/data`
- `references/session-db-fix.md`

_Importance: 8 · Confidence: 1_
