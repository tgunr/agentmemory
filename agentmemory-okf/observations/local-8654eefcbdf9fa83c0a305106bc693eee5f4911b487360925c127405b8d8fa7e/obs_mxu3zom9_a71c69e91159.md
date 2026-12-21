---
type: CommandRun
title: Migrated agent memory store and restarted mcp-agentmemory service
description: Stopped service, copied 20,758 files into /opt/mcp/agentmemory/data, started with local embeddings
resource: agentmemory://observation/obs_mxu3zom9_a71c69e91159
tags: ["systemd user service", "agent memory migration", "local embeddings", "health check endpoint", "commandrun"]
timestamp: 2026-12-19T07:41:56.193468+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 6
confidence: 1
---
# Summary

A migration of the agent memory store was performed by stopping the user systemd service, copying 20,758 files from a scratch migration directory into /opt/mcp/agentmemory/data, then restarting the service with local embeddings. The service came up successfully (rc=0, active) and responded healthy on its livez endpoint, confirming the migrated store is operational.

## Facts
- Command ran on /home/davec with 180s timeout; duration 76512ms; exit code 0
- Stopped mcp-agentmemory.service via systemctl --user before migration
- Copied store from ~/.hermes/kanban/scratch-am-migrate-20261219/data to /opt/mcp/agentmemory/data; 20758 files installed including state_store.db and stream_store/
- Started mcp-agentmemory.service; start rc=0; systemctl reports active
- Health check http://127.0.0.1:3111/agentmemory/livez returned {"service":"agentmemory","status":"ok","viewerPort":3113,"viewerSkipped":false}
- Command was flagged for delete in root path and auto-approved by smart approval

## Concepts
- systemd user service
- agent memory migration
- local embeddings
- health check endpoint

## Files
- `/opt/mcp/agentmemory/data`
- `/home/davec/.hermes/kanban/scratch-am-migrate-20261219/data`

_Importance: 6 · Confidence: 1_
