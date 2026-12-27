---
type: CommandRun
title: Queried Basic Memory DB for buildbotics basename relations
description: Diagnostic sqlite3 query against /Users/davec/.basic-memory/memory.db
resource: agentmemory://observation/obs_mtg2ggc8_3c2715962c3c
tags: ["SQLite query", "Basic Memory memory.db", "relation table", "links_to relation", "basename shell check", "commandrun"]
timestamp: 2026-08-30T17:11:23.559361+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 3
confidence: 1
---
# Summary

A diagnostic query was run against the local Basic Memory SQLite database to inspect link relations involving buildbotics and basename handling. It revealed a single links_to relation (id 757) containing a shell basename extension check, and confirmed that relation types are limited to '**' and 'links_to'.

## Facts
- Ran a python3 sqlite3 query on /Users/davec/.basic-memory/memory.db inspecting the relation table for targets matching 'basename' or 'buildbotics'.
- One matching relation found: id 757, from_id 5, relation_type 'links_to', to_name '"$(basename "$link")" != *.*'.
- Distinct relation_type values in the relation table are only '**' and 'links_to'.
- No other rows matched the basename/buildbotics search patterns.

## Concepts
- SQLite query
- Basic Memory memory.db
- relation table
- links_to relation
- basename shell check

## Files
- `/Users/davec/.basic-memory/memory.db`

_Importance: 3 · Confidence: 1_
