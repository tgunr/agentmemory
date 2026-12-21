---
type: CommandRun
title: Diagnosed port 3111 listener and agentmemory systemd service status
description: Terminal diagnostic command run by post_tool_call hook
resource: agentmemory://observation/obs_mxu51koq_e43d6d64abc2
tags: ["systemd user service", "port 3111", "agentmemory MCP daemon", "iii Worker Compose", "commandrun"]
timestamp: 2026-12-19T08:11:24.026256+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 5
confidence: 1
---
# Summary

A shell command checked what serves port 3111 and inspected relevant systemd units. It found an http process (pid 2125243) bound to port 3111, confirmed the user service mcp-agentmemory.service is active, and noted the system agentmemory.service is inactive and disabled. The service unit file reveals it launches /opt/mcp/agentmemory/start.sh as a oneshot service and stops via a Node.js CLI.

## Facts
- An http process (pid=2125243) is listening on 0.0.0.0:3111
- User systemd service mcp-agentmemory.service is active
- System agentmemory.service is inactive and disabled
- mcp-agentmemory.service is a oneshot service running /opt/mcp/agentmemory/start.sh as user davec
- Service ExecStop is /usr/bin/node /opt/mcp/agentmemory/dist/cli.mjs stop
- Service description references iii Worker Compose: REST+MCP :3111, viewer :3113, engine :49134
- Service environment file is /opt/mcp/agentmemory/agentmemory.env

## Concepts
- systemd user service
- port 3111
- agentmemory MCP daemon
- iii Worker Compose

## Files
- `/home/davec/.config/systemd/user/mcp-agentmemory.service`
- `/opt/mcp/agentmemory/start.sh`
- `/opt/mcp/agentmemory/agentmemory.env`
- `/opt/mcp/agentmemory/dist/cli.mjs`

_Importance: 5 · Confidence: 1_
