---
type: CommandRun
title: Agentmemory compose engine verified: iii 0.25.1, 3/3 workers ready
description: Tail of ~/.agentmemory/compose-3111.log confirming a healthy local agentmemory stack
resource: agentmemory://observation/obs_mxu7uuci_247c221bdb63
tags: ["docker compose", "iii engine", "agentmemory", "worker deployment", "local stack health check", "commandrun"]
timestamp: 2026-12-19T09:30:08.802102+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 2
confidence: 1
---
# Summary

The agent ran a log check on the local agentmemory compose deployment and confirmed the stack booted successfully. The iii engine is up on ws://127.0.0.1:49134 with the state and http workers plus the agentmemory local worker all ready. This verifies the environment is healthy for agentmemory operations.

## Facts
- Command: cd /home/davec && tail -40 ~/.agentmemory/compose-3111.log | cut -c1-220; exit code 0, no errors
- Engine Ready: iii 0.25.1 in 2.4s; PID 2525505
- Compose serving engine at ws://127.0.0.1:49134 with namespace agentmemory-3111
- Workers deployed: state 0.22.22, http 0.22.8, agentmemory local — all ready, 3/3 running in 917ms
- Compose project loaded from /alpha/data/agentmemory/compose/worker-compose.yaml
- Engine config: /home/davec/data/agentmemory/compose-state/compose-ebffed10/agentmemory-3111/engine-config.yaml
- Engine log: /home/davec/data/agentmemory/compose-state/compose-ebffed10/agentmemory-3111/engine.log; live tail via tail -f on that path
- No downloads; state and http workers installed api.workers.iii.dev/state@0.22.22 and api.workers.iii.dev/http@0.22.8

## Concepts
- docker compose
- iii engine
- agentmemory
- worker deployment
- local stack health check

## Files
- `/home/davec/data/agentmemory/compose-state/compose-ebffed10/agentmemory-3111/engine.log`
- `/home/davec/data/agentmemory/compose-state/compose-ebffed10/agentmemory-3111/engine-config.yaml`
- `/alpha/data/agentmemory/compose/worker-compose.yaml`
- `/home/davec/.agentmemory/compose-3111.log`

_Importance: 2 · Confidence: 1_
