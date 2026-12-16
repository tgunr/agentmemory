---
type: CommandRun
title: Verify agentmemory service status
description: Checking process residency, port bindings, and health endpoints
resource: agentmemory://observation/obs_mxlwi3yk_886807e7ce80
tags: ["service health check", "process monitoring", "port binding", "livez endpoint", "commandrun"]
timestamp: 2026-12-13T13:50:09.548120+00:00
source: agentmemory
session_id: 20261213_073925_1146c6
importance: 5
confidence: 1
---
# Summary

The user executed a diagnostic command to ensure the agentmemory service remained operational after a restoration. The service is confirmed healthy via lsof and the livez endpoint, with both the iii controller and the node worker active.

## Facts
- Process 30461 (iii) is running with config /Users/davec/MCP_Local/agentmemory/iii-config.yaml
- Process 30473 (node dist/index.mjs) is running
- Port 3111 is bound to iii (PID 30461)
- Port 3113 is bound to node (PID 30473)
- Port 6379 is bound to redis-server (PID 29871)
- Health check /agentmemory/livez returns status: ok
- The stdout log is very large: ~1.6GB

## Concepts
- service health check
- process monitoring
- port binding
- livez endpoint

## Files
- `/Users/davec/MCP_Local/agentmemory/iii-config.yaml`
- `/tmp/agentmemory.stdout.log`
- `/tmp/agentmemory.stderr.log`

_Importance: 5 · Confidence: 1_
