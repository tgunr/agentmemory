---
type: CommandRun
title: Verified mcp-agentmemory service on port 3111
description: Post-tool output from terminal diagnostic command
resource: agentmemory://observation/obs_mxx1wr0w_2a0cadb50172
tags: ["systemd user service", "HTTP listener on port 3111", "mcp-agentmemory service health check", "commandrun"]
timestamp: 2026-12-21T09:06:58.640313+00:00
source: agentmemory
session_id: local-def568b2a1f7614b89670b1d660681c7947126fdab58bc3a89b97a1b0e3b0a38
importance: 4
confidence: 1
---
# Summary

A diagnostic terminal command confirmed that port 3111 is serving HTTP traffic via the mcp-agentmemory process and that the user-level systemd service is both active and enabled. This verifies the service is running correctly and configured to start automatically.

## Facts
- Port 3111 is LISTEN on 0.0.0.0 by process "http" pid 2060549 fd 15
- systemctl --user is-active mcp-agentmemory.service returns "active"
- systemctl --user is-enabled mcp-agentmemory.service returns "enabled"
- Command completed in 437 ms with exit code 0 and no error

## Concepts
- systemd user service
- HTTP listener on port 3111
- mcp-agentmemory service health check

_Importance: 4 · Confidence: 1_
