---
type: CommandRun
title: Agentmemory service health check after 90s sleep
description: Verified systemd user service, TCP listeners, and live health endpoint
resource: agentmemory://observation/obs_mxu6v0ui_efe25ec7fa5d
tags: ["agentmemory MCP service", "systemd user service health check", "TCP port listening check", "health endpoint curl", "iii engine", "commandrun"]
timestamp: 2026-12-19T09:02:17.610977+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 4
confidence: 1
---
# Summary

The command waited 90 seconds, then checked the agentmemory user service, listening ports, and health endpoint. The service state was still activating while the health endpoint returned ok, and logs showed the iii engine version and a newly started Compose daemon.

## Facts
- Command slept 90 seconds and ran health checks with a 150s timeout; total duration was about 93154 ms.
- systemctl --user is-active mcp-agentmemory.service returned 'activating', so the unit was not yet reported active.
- ss showed a listener on 0.0.0.0:3111; no :3113 listener appeared in the filtered output.
- curl http://127.0.0.1:3111/agentmemory/livez returned JSON with service agentmemory and status ok; viewerPort was null and viewerSkipped false.
- Agentmemory log tail showed Using iii at /home/davec/.agentmemory/bin/iii (v0.25.1) and Compose daemon started with pid 2492488.

## Concepts
- agentmemory MCP service
- systemd user service health check
- TCP port listening check
- health endpoint curl
- iii engine

## Files
- `/opt/mcp/logs/agentmemory.log`

_Importance: 4 · Confidence: 1_
