---
type: CommandRun
title: AM config path refs, disk space, and lock file check
description: Ran grep for /opt/mcp/agentmemory/data references, df, and find for .lock files
resource: agentmemory://observation/obs_mxu54ap9_2d6bd0eed376
tags: ["configuration path references", "disk space monitoring", "compose lock files", "commandrun"]
timestamp: 2026-12-19T08:13:31.053730+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 5
confidence: 1
---
# Summary

Executed a diagnostic command to locate all config references to /opt/mcp/agentmemory/data, check disk usage across key filesystems, and identify active lock files. The grep surfaced multiple YAML, env, and state files hardcoding the AgentMemory data directory, confirming path coupling. Disk space is healthy with 2.3T free on /alpha/data. A compose lock file exists, which may indicate an ongoing or stale compose operation.

## Facts
- Command exited with code 0, no error, duration 8409 ms
- worker-compose.yaml references /opt/mcp/agentmemory/data/compose/config (line 12), /opt/mcp/agentmemory/data/state_store.db (line 32), .agentmemory-filtered.env (line 68), AGENTMEMORY_DATA_DIR and AGENTMEMORY_RUNTIME_DIR (lines 89-90)
- iii-observability.yaml references /opt/mcp/agentmemory/data/observability/traces (line 8)
- engine-config.yaml and state.json reference /opt/mcp/agentmemory/data/compose/config and /opt/mcp/agentmemory/data/compose/worker-compose.yaml
- agentmemory.env sets AGENTMEMORY_DATA_DIR=/opt/mcp/agentmemory/data (line 3)
- Disk: /alpha/data 3.1T total, 792G used, 2.3T avail, 26%; root 1.8T total, 152G used, 1.6T avail, 9%; /home/davec 3.8T total, 457G used, 3.3T avail, 12%
- Lock file found: /opt/mcp/agentmemory/data/compose/worker-compose.lock

## Concepts
- configuration path references
- disk space monitoring
- compose lock files

## Files
- `/opt/mcp/agentmemory/data/compose/worker-compose.yaml`
- `/opt/mcp/agentmemory/data/compose/config/iii-observability.yaml`
- `/opt/mcp/agentmemory/data/compose-state/compose-cd28d163/agentmemory-3111/engine-config.yaml`
- `/opt/mcp/agentmemory/data/compose-state/compose-cd28d163/agentmemory-3111/state.json`
- `/opt/mcp/agentmemory/agentmemory.env`
- `/opt/mcp/agentmemory/data/compose/worker-compose.lock`

_Importance: 5 · Confidence: 1_
