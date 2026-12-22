---
type: CommandRun
title: Find memory observation files in state store
description: Searched for mem:obs* files under /Volumes/AI/agentmemory/data/state_store.db
resource: agentmemory://observation/obs_mrxfag9x_d4bc5e1f103e
tags: ["memory observation files", "state store database", "commandrun"]
timestamp: 2026-07-23T11:23:18.883155+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 3
confidence: 1
---
# Summary

Executed a terminal find command to locate memory observation files matching the pattern mem:obs* within the state_store.db directory. A single file named mem%3Aobs%3Afinal-test.bin was found, indicating stored memory observations exist in this location.

## Facts
- Command used: find /Volumes/AI/agentmemory/data/state_store.db -name 'mem%3Aobs*' 2>/dev/null | head -10
- Found one matching file: /Volumes/AI/agentmemory/data/state_store.db/mem%3Aobs%3Afinal-test.bin
- Exit code was 0 with no errors

## Concepts
- memory observation files
- state store database

## Files
- `/Volumes/AI/agentmemory/data/state_store.db/mem%3Aobs%3Afinal-test.bin`

_Importance: 3 · Confidence: 1_
