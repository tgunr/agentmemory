---
type: CommandRun
title: Inspect session counts in Hermes state.db databases
description: Queried sessions table across main and per-profile SQLite databases
resource: agentmemory://observation/obs_mto6qcmj_f8b6fc898649
tags: ["SQLite inspection", "Hermes state database", "sessions table", "PRAGMA table_info", "per-profile databases", "session activity timestamps", "commandrun"]
timestamp: 2026-09-05T09:33:13.191172+00:00
source: agentmemory
session_id: 20260905_043242_300a05
importance: 5
confidence: 1
---
# Summary

The agent ran a Python script that discovered ~/.hermes/profiles/* directories and iterated over each state.db plus the global ~/.hermes/state.db to report session counts and latest timestamps. The main DB dominates with 1123 sessions and the newest activity, while the 'cc' and 'ai' profiles are the next most active. The 'default' profile DB errored, likely because its sessions table lacks the expected columns or is empty.

## Facts
- Main DB /Users/davec/.hermes/state.db: 1123 sessions, latest started_at=1788600763.032214 (most recent of all DBs)
- Profile personal: 17 sessions, latest=1788064210.3073301
- Profile develop: 31 sessions, latest=1787930371.4406478
- Profile ranch: 3 sessions, latest=1788060608.1282969
- Profile shop: 2 sessions, latest=1784386013.7503932 (oldest activity)
- Profile ai: 127 sessions, latest=1788102010.0133069
- Profile cc: 103 sessions, latest=1788300652.284311
- Profile ollama: 49 sessions, latest=1787674418.501945
- Profile systems: 30 sessions, latest=1786878857.201919
- Profile default: query failed with err='NoneType' object is not subscriptable
- All working DBs use started_at as the time column; none contained last_active or updated_at
- Profile directories enumerated under ~/.hermes/profiles/*; missing or zero-byte DBs are skipped

## Concepts
- SQLite inspection
- Hermes state database
- sessions table
- PRAGMA table_info
- per-profile databases
- session activity timestamps

## Files
- `/Users/davec/.hermes/state.db`
- `/Users/davec/.hermes/profiles/personal/state.db`
- `/Users/davec/.hermes/profiles/develop/state.db`
- `/Users/davec/.hermes/profiles/ranch/state.db`
- `/Users/davec/.hermes/profiles/shop/state.db`
- `/Users/davec/.hermes/profiles/default/state.db`
- `/Users/davec/.hermes/profiles/ai/state.db`
- `/Users/davec/.hermes/profiles/cc/state.db`
- `/Users/davec/.hermes/profiles/ollama/state.db`
- `/Users/davec/.hermes/profiles/systems/state.db`

_Importance: 5 · Confidence: 1_
