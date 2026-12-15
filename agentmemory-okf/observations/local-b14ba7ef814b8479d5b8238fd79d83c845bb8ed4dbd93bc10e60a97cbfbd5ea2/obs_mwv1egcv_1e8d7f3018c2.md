---
type: CommandRun
title: Audit memory compression failures
description: Analyzing state_store.db observation files for data loss
resource: agentmemory://observation/obs_mwv1egcv_1e8d7f3018c2
tags: ["memory compression", "data integrity audit", "state store", "commandrun"]
timestamp: 2026-11-24T18:37:30.319809+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

A Python script was executed to audit the integrity of the agent's memory store. It identified a significant number of failed compression events, distinguishing between those that still hold recoverable content and those that are completely empty.

## Facts
- Total observations scanned: 55,811
- Total failed compressions: 1,190
- Recoverable observations (containing content): 690
- Permanently empty observations: 500
- Total sessions processed: 10,024

## Concepts
- memory compression
- data integrity audit
- state store

## Files
- `/Users/davec/data/agentmemory/data/state_store.db/mem%3Aobs%3A*.bin`

_Importance: 5 · Confidence: 1_
