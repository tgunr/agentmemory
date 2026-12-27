---
type: CommandRun
title: Verified agentmemory backend status on port 3111
description: Diagnostic check for agentmemory backend listener and config
resource: agentmemory://observation/obs_mtf3zzar_2d6b490675ec
tags: ["agentmemory backend", "iii server", "port 3111 listener", "MCP server config", "commandrun"]
timestamp: 2026-08-30T01:06:48.046780+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 5
confidence: 1
---
# Summary

Checked whether the agentmemory backend is listening on port 3111. Confirmed that iii process (PID 17629) is the listener on 127.0.0.1:3111, running with the agentmemory iii-config.yaml. Multiple agentmemory standalone.mjs processes are active. However, the default Hermes config has agentmemory explicitly disabled (enabled: False), though the AGENTMEMORY_URL points to localhost:3111.

## Facts
- Port 3111 is listening on 127.0.0.1 by iii process PID 17629
- iii process runs with config: /Users/davec/MCP_Local/agentmemory/iii-config.yaml
- Multiple node standalone.mjs agentmemory processes are running (PIDs 8219, 70389, 77842, etc.)
- Default config at /Users/davec/.hermes/profiles/default/config.yaml shows agentmemory enabled: False
- AGENTMEMORY_URL env var is set to http://localhost:3111

## Concepts
- agentmemory backend
- iii server
- port 3111 listener
- MCP server config

## Files
- `/Users/davec/MCP_Local/agentmemory/iii-config.yaml`
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs`

_Importance: 5 · Confidence: 1_
