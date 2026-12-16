---
type: CommandRun
title: Inspect agent memory storage
description: Listing contents of /tmp/am-scrub/agentmemory/data/
resource: agentmemory://observation/obs_mxovlmuv_6f2e23af36e8
tags: ["agent memory", "state storage", "SQLite database structure", "commandrun"]
timestamp: 2026-12-15T15:48:12.919198+00:00
source: agentmemory
session_id: local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e
importance: 3
confidence: 0.9
---
# Summary

The agent executed a terminal command to list files and check the file type of the state store in the agent memory directory. This was done to understand the structure of the local agent memory storage.

## Facts
- Directory /tmp/am-scrub/agentmemory/data/ contains state_store.db and stream_store
- The file /tmp/am-scrub/agentmemory/data/state_store.db is identified as a directory by the file command

## Concepts
- agent memory
- state storage
- SQLite database structure

## Files
- `/tmp/am-scrub/agentmemory/data/state_store.db`
- `/tmp/am-scrub/agentmemory/data/stream_store`

_Importance: 3 · Confidence: 0.9_
