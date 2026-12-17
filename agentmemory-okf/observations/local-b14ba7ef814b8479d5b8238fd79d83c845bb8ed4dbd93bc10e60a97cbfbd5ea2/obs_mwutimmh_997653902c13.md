---
type: CommandRun
title: Explore agent memory directory
description: Listing contents of ~/.agentmemory/ to understand memory structure
resource: agentmemory://observation/obs_mwutimmh_997653902c13
tags: ["memory storage structure", "agent state management", "sqlite state store", "commandrun"]
timestamp: 2026-11-24T14:56:48.137800+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 3
confidence: 1
---
# Summary

The agent executed a terminal command to inspect the internal structure of the memory storage directory. This was done to identify where session data, configurations, and state databases are located.

## Facts
- The directory ~/.agentmemory/ contains backups, current-session, data, and engine-state.json
- Configuration is stored in iii-config.yaml
- State is maintained in state_store.db
- The find command returned no .ts, .js, or .mjs files in the first 20 results

## Concepts
- memory storage structure
- agent state management
- sqlite state store

## Files
- `~/.agentmemory/engine-state.json`
- `~/.agentmemory/iii-config.yaml`
- `~/.agentmemory/state_store.db`

_Importance: 3 · Confidence: 1_
