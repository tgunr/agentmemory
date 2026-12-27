---
type: CommandRun
title: Restart ImgTagPlus server on port 5009 then back to default
description: Verify custom-port restart and health endpoint
resource: agentmemory://observation/obs_muoohaur_8582800a666e
tags: ["server restart", "custom port", "health check", "commandrun"]
timestamp: 2026-09-30T22:29:46.416647+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 4
confidence: 1
---
# Summary

Verified that --restart-server with --port 5009 launches the ImgTagPlus Web UI on the requested port and serves /health with 200, persisting the port in the server state file. Then restarted back to the default port 5002, leaving the server running there.

## Facts
- Server stopped PID 9614, started PID 13072 on http://127.0.0.1:5009
- GET /health returned HTTP 200
- Server state file shows ffsa=false, sandbox_dir=null, port=5009
- Second restart restored default port 5002 with PID 13304
- Exit code 0

## Concepts
- server restart
- custom port
- health check

## Files
- `/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/imgtagplus_server_501.json`

_Importance: 4 · Confidence: 1_
