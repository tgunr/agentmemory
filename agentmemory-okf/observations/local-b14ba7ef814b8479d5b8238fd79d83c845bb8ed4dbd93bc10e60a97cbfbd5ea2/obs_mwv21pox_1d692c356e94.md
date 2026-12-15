---
type: CommandRun
title: Analyze observation database integrity
description: Scanning state_store.db for failed compression entries
resource: agentmemory://observation/obs_mwv21pox_1d692c356e94
tags: ["data integrity audit", "compression failure", "state store", "memory recovery", "commandrun"]
timestamp: 2026-11-24T18:55:35.505905+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

A Python script was executed to audit the memory state store files. It identified a subset of failed compression observations, distinguishing between those that contain recoverable data and those that are empty.

## Facts
- Total observations scanned: 55,827
- Total failed compressions: 1,147
- Recoverable failed observations (with content): 665
- Permanently empty failed observations: 482

## Concepts
- data integrity audit
- compression failure
- state store
- memory recovery

## Files
- `/Users/davec/data/agentmemory/data/state_store.db/mem%3Aobs%3A*.bin`

_Importance: 5 · Confidence: 1_
