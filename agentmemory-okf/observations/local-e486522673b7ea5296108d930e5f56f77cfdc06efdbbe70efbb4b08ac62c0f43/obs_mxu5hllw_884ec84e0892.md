---
type: CommandRun
title: State store migration verification revealed missing keys and size mismatches
description: Compared old store /home/davec/data/agentmemory/state_store.db against live store /opt/mcp/agentmemory/data/state_store.db
resource: agentmemory://observation/obs_mxu5hllw_884ec84e0892
tags: ["state store migration", "key-value store verification", "agent memory data consistency", "commandrun"]
timestamp: 2026-12-19T08:23:51.716375+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 6
confidence: 1
---
# Summary

A verification command compared an old agent memory state store with the live store during migration. The live store is missing multiple keys present in the old store, including audit, leases, signals, sketches, and numerous obs session files, and common keys show differing sizes, indicating incomplete or divergent data migration.

## Facts
- Command listed old store keys (31-key store, sample of 12 shown) and checked each key's presence in the live store
- Live store missing keys: mem%3Aaudit.bin, mem%3Aleases.bin, mem%3Asignals.bin, mem%3Asketches.bin, and 12 mem%3Aobs%3A*.bin session/observation files
- Size mismatches for common keys: mem%3Ahealth.bin old=17996 live=3544; mem%3Aslots.bin old=1596 live=6672; mem%3Aslots%3Aglobal.bin old=952 live=1012
- Terminal exit code 0, duration 258ms, no error; task_id local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43

## Concepts
- state store migration
- key-value store verification
- agent memory data consistency

## Files
- `/home/davec/data/agentmemory/state_store.db`
- `/opt/mcp/agentmemory/data/state_store.db`

_Importance: 6 · Confidence: 1_
