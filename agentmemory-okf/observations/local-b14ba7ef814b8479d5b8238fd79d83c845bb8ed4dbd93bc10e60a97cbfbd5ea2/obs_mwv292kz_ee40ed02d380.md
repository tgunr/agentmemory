---
type: CommandRun
title: Audit memory state store for failed compressions
description: Running diagnostics on binary observation files
resource: agentmemory://observation/obs_mwv292kz_ee40ed02d380
tags: ["memory compression audit", "state store diagnostics", "data recovery", "commandrun"]
timestamp: 2026-11-24T19:01:18.803912+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

A Python script was executed to scan the local state store database files for corrupted or failed memory compressions. The audit identifies a significant number of recoverable observations that can potentially be re-processed.

## Facts
- Total observations found: 55833
- Total failed compressions: 1147
- Recoverable observations (containing content): 665
- Permanently empty observations: 482
- Files analyzed are located in /Users/davec/data/agentmemory/data/state_store.db/

## Concepts
- memory compression audit
- state store diagnostics
- data recovery

## Files
- `/Users/davec/data/agentmemory/data/state_store.db/mem%3Aobs%3A*.bin`

_Importance: 5 · Confidence: 1_
