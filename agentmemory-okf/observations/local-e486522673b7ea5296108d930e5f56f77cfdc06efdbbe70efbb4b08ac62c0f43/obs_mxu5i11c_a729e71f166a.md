---
type: CommandRun
title: Compared old and live agent memory stores
description: Python script inspected binary memory DB files in two state_store locations
resource: agentmemory://observation/obs_mxu5i11c_a729e71f166a
tags: ["agent memory store migration", "state_store.db binary JSON inspection", "memory overlap analysis", "commandrun"]
timestamp: 2026-12-19T08:24:11.712373+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 5
confidence: 1
---
# Summary

A diagnostic Python script compared the legacy memory store at /home/davec/data/agentmemory/state_store.db against the live MCP store at /opt/mcp/agentmemory/data/state_store.db. It found 19 old memories versus 8040 live memories with zero overlap, and enumerated 12 old observation session files containing small dictionaries (1-10 entries each). This confirms the old store is largely superseded by the live store.

## Facts
- Old memories count: 19; live memories count: 8040; overlap: 0
- 12 old observation sessions found under /home/davec/data/agentmemory/state_store.db/
- Old obs session sizes range from 1 to 10 dict entries
- Command executed via heredoc python3 and was auto-approved by a saved 'always' approval
- Exit code 0, duration 1667ms, no errors

## Concepts
- agent memory store migration
- state_store.db binary JSON inspection
- memory overlap analysis

## Files
- `/home/davec/data/agentmemory/state_store.db/mem%3Amemories.bin`
- `/opt/mcp/agentmemory/data/state_store.db/mem%3Amemories.bin`
- `/home/davec/data/agentmemory/state_store.db/`

_Importance: 5 · Confidence: 1_
