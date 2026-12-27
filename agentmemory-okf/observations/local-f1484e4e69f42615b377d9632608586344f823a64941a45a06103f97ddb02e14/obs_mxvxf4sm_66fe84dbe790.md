---
type: CommandRun
title: AgentMemory liveness probe on two endpoints
description: Curl checks of /agentmemory/livez on localhost and 10.1.2.1
resource: agentmemory://observation/obs_mxvxf4sm_66fe84dbe790
tags: ["health check", "liveness probe", "agentmemory", "API authentication", "commandrun"]
timestamp: 2026-12-20T14:13:32.036313+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 4
confidence: 1
---
# Summary

Probed the agentmemory service liveness endpoint on localhost and remote host 10.1.2.1; both livez checks returned ok, while remote /health returned unauthorized, showing differing auth requirements between endpoints.

## Facts
- http://127.0.0.1:3111/agentmemory/livez returned {"service":"agentmemory","status":"ok","vector":{"size":0},"viewerPort":3113,"viewerSkipped":false}
- http://10.1.2.1:3111/agentmemory/livez returned {"service":"agentmemory","status":"ok","viewerPort":3113,"viewerSkipped":false}
- http://10.1.2.1:3111/agentmemory/health returned {"error":"unauthorized"}
- probe ran via hermes_tools.terminal with 4s curl timeout

## Concepts
- health check
- liveness probe
- agentmemory
- API authentication

_Importance: 4 · Confidence: 1_
