---
type: CommandRun
title: AM service status and data directory inspection
description: Python code via hermes_tools terminal querying am status and listing data dir
resource: agentmemory://observation/obs_mxvxap3k_c7a58a425cb0
tags: ["Agent Memory service", "state store", "stream store", "binary segment files", "Hermes tools terminal", "commandrun"]
timestamp: 2026-12-20T14:10:05.071267+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 4
confidence: 1
---
# Summary

The agent ran Python code via hermes_tools terminal to check the Hermes Agent Memory (AM) service status and inspect the data directory layout. The AM service reports healthy with an empty vector index (size 0) on viewer port 3113. The data directory totals 820M, split between a 572M state_store.db and 248M stream_store, containing numerous binary segment files for memory, graph edges/nodes, audit logs, and observation indexes dated mostly Nov-Dec 2026.

## Facts
- AM service status: service=agentmemory, status=ok, vector size=0, viewerPort=3113, viewerSkipped=False
- Data directory /Users/davec/data/agentmemory/data/ contains state_store.db and stream_store
- Disk usage: data dir=820M, state_store.db=572M, stream_store=248M
- state_store.db contains binary segment files: mem%3A*.bin, graph%3A*.bin, idx%3Aobs%3A*.bin, audit files, config.bin, health.bin
- File dates range from Aug 2026 to Dec 20 2026, with most activity on Dec 19-20, 2026

## Concepts
- Agent Memory service
- state store
- stream store
- binary segment files
- Hermes tools terminal

## Files
- `/Users/davec/data/agentmemory/data/state_store.db`
- `/Users/davec/data/agentmemory/data/stream_store`

_Importance: 4 · Confidence: 1_
