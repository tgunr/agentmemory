---
type: CommandRun
title: Restarted mcp-agentmemory service and verified listeners
description: Service restarted successfully after checking AGENTMEMORY env settings
resource: agentmemory://observation/obs_mxu6bpr9_01de5fb3fecb
tags: ["agentmemory", "systemd user service", "service restart", "port binding", "commandrun"]
timestamp: 2026-12-19T08:47:16.773310+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 5
confidence: 1
---
# Summary

The command restarted the agentmemory user service and confirmed it became active. It also verified the expected network listeners, including port 3111 bound on all interfaces. No matching AGENTMEMORY_REST_HOST or AGENTMEMORY_VIEWER_HOST lines were printed from the environment file.

## Facts
- Stopped and started the user systemd service mcp-agentmemory.service.
- Service start returned rc=0 and systemctl reported active.
- Listening sockets observed: 0.0.0.0:3111, 127.0.0.1:49134, and 127.0.0.1:3113.
- The grep for AGENTMEMORY_REST_HOST or AGENTMEMORY_VIEWER_HOST in ~/.agentmemory/.env produced no output.
- The service restart command was auto-approved by smart approval.

## Concepts
- agentmemory
- systemd user service
- service restart
- port binding

## Files
- `/home/davec/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
