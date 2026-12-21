---
type: CommandRun
title: mcp-agentmemory user service active on port 3111
description: Verified systemd user service and port listening for user davec
resource: agentmemory://observation/obs_mxv0vwf4_698e6c8f7587
tags: ["systemd user services", "loginctl linger", "mcp-agentmemory", "port 3111 listening", "commandrun"]
timestamp: 2026-12-19T23:02:47.008264+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

A terminal command verified that user lingering is enabled for davec, the mcp-agentmemory systemd user service is enabled and active, and TCP port 3111 is listening on all interfaces. This confirms the memory compression agent service is running and reachable after the lingering setup.

## Facts
- loginctl enable-linger davec confirmed Linger=yes
- systemctl --user reports mcp-agentmemory as enabled and active
- Port 3111 is listening on 0.0.0.0 in LISTEN state
- Command completed with exit code 0 and no errors
- XDG_RUNTIME_DIR exported to /run/user/$(id -u) for user session context

## Concepts
- systemd user services
- loginctl linger
- mcp-agentmemory
- port 3111 listening

_Importance: 5 · Confidence: 1_
