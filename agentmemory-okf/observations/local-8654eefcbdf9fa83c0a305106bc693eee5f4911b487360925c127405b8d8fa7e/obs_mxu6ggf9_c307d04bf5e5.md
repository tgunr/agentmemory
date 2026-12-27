---
type: CommandRun
title: Check mcp-agentmemory service and API/viewer endpoints
description: Post-45s diagnostic from /home/davec using user systemd and port/curl probes
resource: agentmemory://observation/obs_mxu6ggf9_c307d04bf5e5
tags: ["systemd service status", "MCP agentmemory", "port listening check", "curl health endpoint", "commandrun"]
timestamp: 2026-12-19T08:50:57.957310+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 3
confidence: 1
---
# Summary

A diagnostic check waited 45 seconds and probed the local mcp-agentmemory service, listening ports, and remote endpoints via 10.1.2.1. The API liveness endpoint responded 200, while the service was still activating and the viewer on port 3113 was unreachable.

## Facts
- Command ran after a 45-second sleep and completed successfully with exit_code 0 in about 45436 ms.
- systemctl --user is-active mcp-agentmemory.service returned "activating" under XDG_RUNTIME_DIR=/run/user/501.
- ss -ltn showed listeners on 0.0.0.0:3111 and 127.0.0.1:49134; no listener for :3113 was shown.
- curl to http://10.1.2.1:3111/agentmemory/livez returned HTTP 200.
- curl to http://10.1.2.1:3113/ returned HTTP 000, indicating the viewer endpoint was unreachable or not responding.

## Concepts
- systemd service status
- MCP agentmemory
- port listening check
- curl health endpoint

_Importance: 3 · Confidence: 1_
