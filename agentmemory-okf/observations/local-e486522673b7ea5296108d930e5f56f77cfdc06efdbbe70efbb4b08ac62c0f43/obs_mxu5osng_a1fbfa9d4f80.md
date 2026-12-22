---
type: CommandRun
title: Agent memory migration backup created
description: Pre-merge backups of old-store, state_store.db, and stream_store
resource: agentmemory://observation/obs_mxu5osng_a1fbfa9d4f80
tags: ["agent memory migration", "data backup", "state store", "stream store", "commandrun"]
timestamp: 2026-12-19T08:29:27.436565+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 5
confidence: 1
---
# Summary

Before merging agent memory stores, backups were created of both the old agentmemory directory and the live MCP agentmemory data stores into a timestamped migration directory. The state_store.db (40MB) and stream_store (24MB) were preserved alongside the old-store (324KB) to allow rollback if the merge fails.

## Facts
- Backup directory: /home/davec/data/.am-migration-20261219/
- old-store copied from /home/davec/data/agentmemory/ (324K)
- live-store-before-merge copied from /opt/mcp/agentmemory/data/state_store.db (40M)
- live-stream_store-before-merge copied from /opt/mcp/agentmemory/data/stream_store (24M)
- Exit code: 0, status: ok, duration: 7162 ms

## Concepts
- agent memory migration
- data backup
- state store
- stream store

## Files
- `/home/davec/data/.am-migration-20261219/`
- `/home/davec/data/agentmemory/`
- `/opt/mcp/agentmemory/data/state_store.db`
- `/opt/mcp/agentmemory/data/stream_store`

_Importance: 5 · Confidence: 1_
