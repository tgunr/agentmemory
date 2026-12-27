---
type: CommandRun
title: Agentmemory data migration and service startup verification
description: Restored 20758 data files and verified the mcp-agentmemory service is running and reachable
resource: agentmemory://observation/obs_mxu70ony_53e3d15240a1
tags: ["agentmemory MCP server", "systemd user service (mcp-agentmemory.service)", "rsync data migration", "health check endpoint /agentmemory/livez", "port verification (3111, 3113)", "commandrun"]
timestamp: 2026-12-19T09:06:41.758314+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 7
confidence: 1
---
# Summary

A large agentmemory dataset was migrated into /opt/mcp/agentmemory/data and the systemd user service was restarted and verified. All checks passed: the service is up, the viewer is reachable over both remote and loopback addresses, and the health endpoint reports ok. This confirms the migration and deployment are operational.

## Facts
- Copied ~/.hermes/kanban/scratch-am-migrate-20261219/data/ to /opt/mcp/agentmemory/data/ with rsync -a; destination contained 20758 files
- Started mcp-agentmemory.service via systemctl --user (start rc=0, timeout 120s)
- Service listening on 0.0.0.0:3113 (viewer), 0.0.0.0:3111 (API), and 127.0.0.1:49134
- Viewer HTTP GET returned 200 for both http://10.1.2.1:3113/ and http://127.0.0.1:3113/
- Health check GET /agentmemory/livez returned {"service":"agentmemory","status":"ok","viewerPort":3113,"viewerSkipped":false}
- Total command duration was 78768 ms

## Concepts
- agentmemory MCP server
- systemd user service (mcp-agentmemory.service)
- rsync data migration
- health check endpoint /agentmemory/livez
- port verification (3111, 3113)

## Files
- `/opt/mcp/agentmemory/data`
- `~/.hermes/kanban/scratch-am-migrate-20261219/data`

_Importance: 7 · Confidence: 1_
