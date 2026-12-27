---
type: CommandRun
title: Locate PVE AgentMemory data storage directory
description: SSH into 10.1.2.1 to inspect running processes and storage paths
resource: agentmemory://observation/obs_mxvxfndp_8a04d59eda15
tags: ["AgentMemory storage", "SSH process inspection", "iii engine", "PVE AM", "commandrun"]
timestamp: 2026-12-20T14:13:56.124156+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

The code SSH'd into host 10.1.2.1 to determine where PVE's AgentMemory (AM) stores its data. By inspecting running processes and candidate directories, it found that the AM engine runs under user davec with compose state in /home/davec/data/agentmemory/..., while the actual data storage directory is /root/.agentmemory.

## Facts
- SSH connection to 10.1.2.1 as user davec succeeded with BatchMode
- Running processes include iii compose worker (namespace agentmemory-3111), iii-compose-reaper, iii engine with config at /home/davec/data/agentmemory/compose-state/compose-ebffed10/agentmemory-3111/engine-config.yaml
- Node process runs dist/index.mjs as user davec (PID 2060666)
- AgentMemory storage directory found at /root/.agentmemory
- Worker compose file located at /home/davec/data/agentmemory/compose/worker-compose.yaml

## Concepts
- AgentMemory storage
- SSH process inspection
- iii engine
- PVE AM

## Files
- `/root/.agentmemory`
- `/home/davec/data/agentmemory/compose/worker-compose.yaml`
- `/home/davec/data/agentmemory/compose-state/compose-ebffed10/agentmemory-3111/engine-config.yaml`

_Importance: 5 · Confidence: 1_
