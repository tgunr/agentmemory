---
type: CommandRun
title: Inspected remote agentmemory storage usage
description: SSH to 10.1.2.1 (root@pve) listed data and runtime directories
resource: agentmemory://observation/obs_mxvxwor9_89de65a9043b
tags: ["remote server inspection", "agentmemory storage", "disk usage", "commandrun"]
timestamp: 2026-12-20T14:27:11.060158+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 4
confidence: 1
---
# Summary

Remote inspection confirmed the agentmemory installation layout and current storage footprint. The largest components are the archive at 309M and state_store.db at 218M, with stream_store at 100M.

## Facts
- Connected to host 10.1.2.1 as root with hostname pve.
- /home/davec/data/agentmemory contains _archive, compose, compose-state, observability, state_store.db, stream_store, agentmemory.nohup.
- Disk usage includes compose-state 19M, stream_store 100M, state_store.db 218M, and _archive 309M.
- /home/davec/.agentmemory contains agentmemory-service.pid, agentmemory-wrapper.sh, bin, compose-3111.log, engine-state.json, iii-engine.pid, preferences.json, and standalone.json.

## Concepts
- remote server inspection
- agentmemory storage
- disk usage

## Files
- `/home/davec/data/agentmemory`
- `/home/davec/.agentmemory`

_Importance: 4 · Confidence: 1_
