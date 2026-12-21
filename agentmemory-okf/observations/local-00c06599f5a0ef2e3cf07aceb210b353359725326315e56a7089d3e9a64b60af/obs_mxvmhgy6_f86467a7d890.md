---
type: CommandRun
title: Inspected agentmemory directory and disk usage
description: Ran ls -la and df -h on /home/davec/data/agentmemory
resource: agentmemory://observation/obs_mxvmhgy6_f86467a7d890
tags: ["agentmemory storage", "disk space check", "state_store.db", "commandrun"]
timestamp: 2026-12-20T09:07:25.326389+00:00
source: agentmemory
session_id: local-00c06599f5a0ef2e3cf07aceb210b353359725326315e56a7089d3e9a64b60af
importance: 2
confidence: 1
---
# Summary

The agent inspected the agentmemory storage directory and its underlying disk capacity to verify health and available space. The directory structure and layout were confirmed, and the filesystem is nearly empty (1% used), so storage is not a constraint.

## Facts
- Directory /home/davec/data/agentmemory contains agentmemory.nohup, _archive, compose, compose-state, observability, state_store.db, and stream_store.
- state_store.db is 10796 bytes (modified Dec 20 03:07); stream_store directory is 10019 bytes (modified Nov 23 09:18).
- Filesystem mounted at /alpha/data/agentmemory reports 2.3T total, 638M used, 2.3T available, 1% utilization.
- Command exited with code 0 and no errors; duration 405ms.

## Concepts
- agentmemory storage
- disk space check
- state_store.db

## Files
- `/home/davec/data/agentmemory/state_store.db`
- `/home/davec/data/agentmemory/stream_store`
- `/home/davec/data/agentmemory/agentmemory.nohup`

_Importance: 2 · Confidence: 1_
