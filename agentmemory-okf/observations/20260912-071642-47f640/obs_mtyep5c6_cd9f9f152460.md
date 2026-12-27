---
type: CommandRun
title: Port 9333 DevTools probe: connection refused, no listener
description: Investigating Chrome DevTools debugging port from DevToolsActivePort
resource: agentmemory://observation/obs_mtyep5c6_cd9f9f152460
tags: ["Chrome DevTools remote debugging", "port availability check", "stale DevToolsActivePort", "commandrun"]
timestamp: 2026-09-12T13:13:55.776147+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

Probed localhost:9333 to confirm whether Chrome's DevTools remote debugging endpoint was live. The connection was refused and lsof showed no listener on that port, so the DevToolsActivePort reference is stale and no Chrome instance is currently exposing DevTools on 9333.

## Facts
- HTTP GET http://localhost:9333/json returned Connection refused (Errno 61)
- lsof -iTCP:9333 -sTCP:LISTEN returned no listening process (only an smbfs TimeMachine stat warning)
- Port 9333 has no active listener, indicating DevToolsActivePort file is stale or Chrome not running with remote debugging

## Concepts
- Chrome DevTools remote debugging
- port availability check
- stale DevToolsActivePort

## Files
- `DevToolsActivePort`

_Importance: 4 · Confidence: 1_
