---
type: CommandRun
title: Export one agentmemory session via local API
description: curl POST to 127.0.0.1:3111/agentmemory/export succeeded
resource: agentmemory://observation/obs_mxvy1sjg_a15b3f48bbd7
tags: ["agentmemory export API", "curl", "local service", "commandrun"]
timestamp: 2026-12-20T14:31:09.243908+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 4
confidence: 1
---
# Summary

The command successfully requested a one-session export from the local agentmemory service. The response metadata indicates a 68 MB export containing 2 observations, with 10,680 total sessions available.

## Facts
- Used a bearer token read from ~/.agentmemory/.env without exposing it.
- POSTed JSON {"maxSessions":1,"offset":0} to http://127.0.0.1:3111/agentmemory/export?maxSessions=1&offset=0.
- Curl returned HTTP 200 and downloaded 162 bytes to /tmp/exp1.json.
- Export metadata reports 68263118 bytes, 2 observations, 1 session, and 10680 total sessions.
- Generated export path is /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/agentmemory-export-mem-15880.json.

## Concepts
- agentmemory export API
- curl
- local service

## Files
- `/tmp/exp1.json`
- `/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/agentmemory-export-mem-15880.json`
- `~/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
