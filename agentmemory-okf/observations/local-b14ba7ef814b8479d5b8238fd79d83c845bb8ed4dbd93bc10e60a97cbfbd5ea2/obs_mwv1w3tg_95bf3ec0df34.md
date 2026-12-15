---
type: CommandRun
title: Audit memory compression failures
description: Analyzing integrity of state_store.db observation files
resource: agentmemory://observation/obs_mwv1w3tg_95bf3ec0df34
tags: ["memory compression", "data integrity audit", "state store", "data recovery", "commandrun"]
timestamp: 2026-11-24T18:51:13.876708+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

Ran a Python script to audit the status of memory compression failures within the local state store. The audit identified a significant number of failed compressions, roughly half of which contain recoverable data (tool output, input, or prompts).

## Facts
- Total observations scanned: 55,824
- Total compression failures: 1,148
- Recoverable failures (with content): 665
- Permanently empty failures: 483
- Files scanned: /Users/davec/data/agentmemory/data/state_store.db/mem%3Aobs%3A*.bin

## Concepts
- memory compression
- data integrity audit
- state store
- data recovery

## Files
- `/Users/davec/data/agentmemory/data/state_store.db/mem%3Aobs%3A*.bin`

_Importance: 5 · Confidence: 1_
