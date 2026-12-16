---
type: CommandRun
title: Search for specific observation ID in memory storage
description: Searching /tmp/am-scrub/agentmemory for identifier obs_mt2xxaj9
resource: agentmemory://observation/obs_mxovlcwm_34f5d7d81274
tags: ["grep search", "agent memory", "state store", "SQLite database", "commandrun"]
timestamp: 2026-12-15T15:48:00.022323+00:00
source: agentmemory
session_id: local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e
importance: 3
confidence: 1
---
# Summary

The agent attempted to locate a specific observation ID within the agent memory directory to trace its origin or content. The search returned no direct file matches, but confirmed the presence of a SQLite database (state_store.db) in the data folder.

## Facts
- Command attempted to grep for 'obs_mt2xxaj9' across data, data.migrated, data.old, and src directories.
- The grep command returned no matching files for the specified ID.
- The 'data' directory contains 'state_store.db' and 'stream_store'.

## Concepts
- grep search
- agent memory
- state store
- SQLite database

## Files
- `/tmp/am-scrub/agentmemory/data/state_store.db`
- `/tmp/am-scrub/agentmemory/data/stream_store`

_Importance: 3 · Confidence: 1_
