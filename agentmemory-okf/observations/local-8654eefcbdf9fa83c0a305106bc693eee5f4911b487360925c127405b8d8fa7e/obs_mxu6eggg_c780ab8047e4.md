---
type: CommandRun
title: Restart mcp-agentmemory.service with viewer host 0.0.0.0
description: Service stuck activating; port 3113 viewer not listening
resource: agentmemory://observation/obs_mxu6eggg_c780ab8047e4
tags: ["systemd user service", "mcp-agentmemory", "service activation timeout", "viewer bind address", "commandrun"]
timestamp: 2026-12-19T08:49:24.688453+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 6
confidence: 1
---
# Summary

Attempted to restart the mcp-agentmemory user service after adding AGENTMEMORY_VIEWER_HOST=0.0.0.0 to its env file so the viewer binds to all interfaces. The service did not finish starting within 100s and remained in "activating" state. The viewer port 3113 never came up, so remote access via 10.1.2.1:3113 fails; only port 3111 (0.0.0.0) and 49134 (localhost) are listening.

## Facts
- Appended AGENTMEMORY_VIEWER_HOST=0.0.0.0 to ~/.agentmemory/.env
- systemctl --user start mcp-agentmemory.service timed out (rc=124) after 100s
- Service state after start: "activating" (not active)
- Port 3111 is listening on 0.0.0.0; port 49134 listening on 127.0.0.1
- Port 3113 (viewer) is NOT listening on any interface
- curl to http://10.1.2.1:3113/ failed with exit code 7 (could not connect)
- Duration ~116s; total command exit code 7

## Concepts
- systemd user service
- mcp-agentmemory
- service activation timeout
- viewer bind address

## Files
- `~/.agentmemory/.env`

_Importance: 6 · Confidence: 1_
