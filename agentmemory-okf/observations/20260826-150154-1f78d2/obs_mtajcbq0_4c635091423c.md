---
type: file_write
title: Create TurboQuant Batch Transfer Example
description: Documenting session migration to Hermes profile state database
resource: agentmemory://observation/obs_mtajcbq0_4c635091423c
tags: ["batch data transfer", "session migration", "TurboQuant", "FTS index rebuilding", "database remapping", "file_write"]
timestamp: 2026-08-26T20:17:27.382034+00:00
source: agentmemory
session_id: 20260826_150154_1f78d2
importance: 4
confidence: 1
---
# Summary

A documentation file was created to record a batch transfer of chat sessions related to TurboQuant into the Hermes AI profile state. The file details the migration logic, classification signals used, and the outcome of the database update.

## Facts
- Sessions moved from `default` to `~/.hermes/profiles/ai/state.db`
- 7 of 8 sessions successfully migrated; one skipped due to existing record
- Migration involved remapping message IDs against target MAX(id) to prevent drops
- Classification signals include TurboQuant provider metadata, specific local paths, and commands like /tq14, /tq27, /tq08, and /tq-stop

## Concepts
- batch data transfer
- session migration
- TurboQuant
- FTS index rebuilding
- database remapping

## Files
- `references/turboquant-batch-transfer-example.md`

_Importance: 4 · Confidence: 1_
