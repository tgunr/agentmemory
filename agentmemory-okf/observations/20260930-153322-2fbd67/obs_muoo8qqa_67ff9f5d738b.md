---
type: CommandRun
title: Checked imgtagplus server process, PID file, and port 5000 status
description: Ran diagnostics from /Users/davec/Desktop/DXF/imgtagplus
resource: agentmemory://observation/obs_muoo8qqa_67ff9f5d738b
tags: ["server health check", "PID file staleness", "port 5000 occupancy", "lsof", "curl HTTP status", "commandrun"]
timestamp: 2026-09-30T22:23:07.087031+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 5
confidence: 1
---
# Summary

Diagnostics were run to determine whether the imgtagplus server is running. The pidfile references PID 88405, but no imgtagplus server process appears in ps output. Port 5000 is occupied by a different process (ControlCe/commplex-main), and the root endpoint returns HTTP 403 while /api/health returns empty, suggesting the imgtagplus server is not actually running on that port despite the stale pidfile.

## Facts
- PID_FILE: /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/imgtagplus_server_501.pid
- STATE_FILE: /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/imgtagplus_server_501.json
- _get_server_pid() returned 88405
- _load_server_config() returned {'ffsa': False, 'sandbox_dir': None}
- ps aux | grep -i "imgtagplus.*server" returned no matching process
- lsof -iTCP:5000 showed ControlCe (PID 4796) listening on commplex-main, not imgtagplus
- curl http://127.0.0.1:5000/api/health returned empty output
- curl root endpoint returned HTTP 403 (root:403)
- Command was flagged by security scan as HIGH risk (nested executable body unresolved) and auto-approved

## Concepts
- server health check
- PID file staleness
- port 5000 occupancy
- lsof
- curl HTTP status

## Files
- `/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/imgtagplus_server_501.pid`
- `/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/imgtagplus_server_501.json`
- `/Users/davec/Desktop/DXF/imgtagplus`

_Importance: 5 · Confidence: 1_
