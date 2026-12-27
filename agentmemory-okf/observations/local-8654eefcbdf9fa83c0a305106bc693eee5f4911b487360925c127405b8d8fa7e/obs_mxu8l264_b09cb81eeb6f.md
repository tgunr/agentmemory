---
type: CommandRun
title: Relocate agentmemory data dir and restart service
description: Changed AGENTMEMORY_DATA_DIR to /home/davec/data/agentmemory; service active; sessions endpoint empty
resource: agentmemory://observation/obs_mxu8l264_b09cb81eeb6f
tags: ["agentmemory service restart", "data directory migration", "systemd user service", "commandrun"]
timestamp: 2026-12-19T09:50:31.996421+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 5
confidence: 1
---
# Summary

Updated the agentmemory data directory path in the env file and restarted the user service. Service came up active and the LAN viewer responds 200, but the local sessions API returned an empty response, indicating possible startup/auth or routing issue worth investigating.

## Facts
- AGENTMEMORY_DATA_DIR updated in ~/.agentmemory/.env from /home/davec/agentmemory to /home/davec/data/agentmemory (line 127)
- mcp-agentmemory.service stopped then started successfully (rc=0), status active
- Sessions endpoint http://127.0.0.1:3111/agentmemory/sessions returned empty body (JSONDecodeError on empty input)
- Viewer LAN endpoint http://10.1.2.1:3113/ returned HTTP 200
- Command auto-approved (stop/restart system service flagged)

## Concepts
- agentmemory service restart
- data directory migration
- systemd user service

## Files
- `~/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
