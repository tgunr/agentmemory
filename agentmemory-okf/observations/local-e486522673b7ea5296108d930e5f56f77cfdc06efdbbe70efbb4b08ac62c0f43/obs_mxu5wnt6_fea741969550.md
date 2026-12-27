---
type: CommandRun
title: Updated MCP agentmemory data path and restarted service
description: Replaced /opt/mcp/agentmemory/data with /home/davec/data/agentmemory in compose file, restarted systemd service
resource: agentmemory://observation/obs_mxu5wnt6_fea741969550
tags: ["systemd user service management", "compose file path migration", "MCP agentmemory configuration", "commandrun"]
timestamp: 2026-12-19T08:35:34.410304+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 6
confidence: 1
---
# Summary

A Python script updated the worker-compose.yaml file to change the MCP agentmemory data directory from /opt/mcp/agentmemory/data to /home/davec/data/agentmemory (6 replacements). The mcp-agentmemory systemd user service was then restarted and verified active, with port 3111 listening and the HTTP process running with the correct cwd and environment configuration.

## Facts
- Replaced 6 references of /opt/mcp/agentmemory/data with /home/davec/data/agentmemory in /home/davec/data/agentmemory/compose/worker-compose.yaml
- Stopped and restarted mcp-agentmemory.service via systemctl --user
- Service is active after restart
- Port 3111 is listening (0.0.0.0:3111)
- HTTP process PID 2374024 with cwd=/home/davec
- AGENTMEMORY_DATA_DIR environment variable configured
- engine-state.json shows file=/home/davec/data/agentmemory/compose/worker-compose.yaml and stateDir=/home/davec/data/agentmemory/compose-state

## Concepts
- systemd user service management
- compose file path migration
- MCP agentmemory configuration

## Files
- `/home/davec/data/agentmemory/compose/worker-compose.yaml`
- `/home/davec/.agentmemory/engine-state.json`

_Importance: 6 · Confidence: 1_
