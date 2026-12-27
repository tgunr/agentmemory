---
type: CommandRun
title: imgtagplus server health check on port 5002
description: Post-tool diagnostic of the local API server and port 5000
resource: agentmemory://observation/obs_muop6yq3_00aa9ab22f42
tags: ["local API server", "HTTP health check", "port 5002", "persisted server configuration", "AirPlay port 5000", "commandrun"]
timestamp: 2026-09-30T22:49:43.752429+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 3
confidence: 1
---
# Summary

A terminal diagnostic confirmed the imgtagplus server is running on port 5002 with healthy root, health, and docs endpoints, while its persisted config sets port 5002 and disables ffsa/sandbox. Port 5000 still answered with 403, consistent with AirPlay remaining occupied. This verifies the service is ready and no obvious local port conflict is present.

## Facts
- Server process PID 13304 has been running for 19:58 and is launched by /Users/davec/.venv/bin/python3 from /Users/davec/Desktop/DXF/imgtagplus (command output truncated at 100 chars).
- Persisted config at /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/imgtagplus_server_501.json is {"ffsa": false, "sandbox_dir": null, "port": 5002}.
- HTTP checks to http://127.0.0.1:5002/health, /, and /docs all returned status 200.
- http://127.0.0.1:5000/ returned HTTP 403; the command labels port 5000 as still AirPlay.

## Concepts
- local API server
- HTTP health check
- port 5002
- persisted server configuration
- AirPlay port 5000

## Files
- `/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/imgtagplus_server_501.json`
- `/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/imgtagplus_server_501.pid`

_Importance: 3 · Confidence: 1_
