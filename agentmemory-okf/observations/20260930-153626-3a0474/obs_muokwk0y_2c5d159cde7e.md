---
type: CommandRun
title: Checked port 5000 listeners and imgtagplus server processes
description: Diagnostic command run in /Users/davec/Desktop/DXF/imgtagplus
resource: agentmemory://observation/obs_muokwk0y_2c5d159cde7e
tags: ["port 5000 listener inspection", "imgtagplus server process", "lsof and ps aux process discovery", "commandrun"]
timestamp: 2026-09-30T20:49:39.679117+00:00
source: agentmemory
session_id: 20260930_153626_3a0474
importance: 5
confidence: 1
---
# Summary

Ran a diagnostic command to identify what is listening on port 5000 and whether the imgtagplus server process is active, plus checking for runtime pid/json marker files in /tmp. The imgtagplus server is confirmed running (PID 88405) and bound to 127.0.0.1:5000, while another unrelated process (ControlCe) also listens on *:5000. No pid/json state files were found in /tmp.

## Facts
- lsof shows TCP *:5000 LISTEN held by ControlCe (PID 4796) on IPv4 and IPv6, and python3.1 (PID 88405) on 127.0.0.1:5000
- ps aux shows imgtagplus/server.py running as PID 88405 via /Users/davec/.venv/bin/python
- No /tmp/imgtagplus_server_*.pid or /tmp/imgtagplus_server_*.json files exist
- Command exited with code 1, likely due to grep/ls finding no matches for the pid/json files

## Concepts
- port 5000 listener inspection
- imgtagplus server process
- lsof and ps aux process discovery

## Files
- `/tmp/imgtagplus_server_*.pid`
- `/tmp/imgtagplus_server_*.json`
- `/Users/davec/.venv/lib/python3.13/site-packages/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
