---
type: CommandRun
title: Compared SQLite session titles between develop and default profiles
description: Python script querying two Hermes state databases for duplicate and clashing session titles
resource: agentmemory://observation/obs_mupx6wkn_1b531dac4170
tags: ["SQLite database query", "session title deduplication", "Hermes profile state comparison", "commandrun"]
timestamp: 2026-10-01T19:21:24.068506+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 3
confidence: 1
---
# Summary

A Python script queried two SQLite databases to check for duplicate session titles within the develop profile and title clashes with the default profile. It found no internal duplicates in develop but identified 4 titles that already exist in the default database, which could cause conflicts during profile synchronization or session migration.

## Facts
- Develop database has 56 total session titles, 47 non-null
- No duplicate titles exist within the develop database
- 4 session titles clash between develop and default databases
- Clashing titles: "Bot Chat", "Preprocess images and convert formats for training", "Implement PNG, SVG, and DXF classification support", "Implement PNG, SVG, and DXF classification support #2"
- Databases: /Users/davec/.hermes/profiles/develop/state.db and /Users/davec/.hermes/state.db

## Concepts
- SQLite database query
- session title deduplication
- Hermes profile state comparison

## Files
- `/Users/davec/.hermes/profiles/develop/state.db`
- `/Users/davec/.hermes/state.db`

_Importance: 3 · Confidence: 1_
