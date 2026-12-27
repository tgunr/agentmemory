---
type: CommandRun
title: Check imgtagplus/flask process and port 5000 status
description: Terminal diagnostic verifying whether imgtagplus runs on port 5000
resource: agentmemory://observation/obs_muoo7xnj_d2dd073620d7
tags: ["port availability check", "Flask web service health check", "process discovery with ps and lsof", "curl HTTP status probe", "commandrun"]
timestamp: 2026-09-30T22:22:29.404889+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 4
confidence: 1
---
# Summary

A diagnostic terminal command was run to confirm whether the imgtagplus Flask application is active on port 5000. No imgtagplus, flask, or python processes matching port 5000 were found, but port 5000 is held by a "ControlCe" process that answers with HTTP 403 on / and empty on /api/status, indicating the target service is not running and the port is occupied elsewhere.

## Facts
- ps aux grep for imgtagplus|flask|python.*5000 returned no matching processes
- lsof -i :5000 shows process "ControlCe" (PID 4796, user davec) listening on port 5000, resolved as service commplex-main
- curl to http://127.0.0.1:5000/ returned HTTP status 403
- curl to http://127.0.0.1:5000/api/status returned an empty response
- Port 5000 is occupied by a non-imgtagplus process; the expected Flask service is not running

## Concepts
- port availability check
- Flask web service health check
- process discovery with ps and lsof
- curl HTTP status probe

_Importance: 4 · Confidence: 1_
