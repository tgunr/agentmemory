---
type: CommandRun
title: Inspect agent memory database status
description: Querying SQLite state store for various memory scopes
resource: agentmemory://observation/obs_mrto3b61_9348ec2bdc41
tags: ["SQLite", "key-value store", "agent memory", "state management", "commandrun"]
timestamp: 2026-07-20T20:18:37.509640+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 3
confidence: 1
---
# Summary

The user executed a shell script to audit the current state of the agent's memory database across multiple categories. The results indicate that the memory store is currently empty, with no records found in any of the defined scopes.

## Facts
- Database path: /Users/davec/data/agentmemory/data/state_store.db/kv.sqlite
- All memory scopes (sessions, summaries, memories, etc.) currently have a count of 0
- No observations with prefix 'mem:obs:' were found

## Concepts
- SQLite
- key-value store
- agent memory
- state management

## Files
- `/Users/davec/data/agentmemory/data/state_store.db/kv.sqlite`

_Importance: 3 · Confidence: 1_
