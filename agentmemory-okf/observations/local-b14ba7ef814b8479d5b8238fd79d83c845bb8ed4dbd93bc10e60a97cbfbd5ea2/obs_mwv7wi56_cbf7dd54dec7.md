---
type: CommandRun
title: Audit observation data corruption
description: Analyzing failed memory compression files in state_store.db
resource: agentmemory://observation/obs_mwv7wi56_cbf7dd54dec7
tags: ["data corruption audit", "memory compression", "state store", "commandrun"]
timestamp: 2026-11-24T21:39:30.138077+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

Ran a Python script to audit binary observation files in the agent memory store. The script identified over 1,100 failed compression entries, distinguishing between those that can be recovered due to having existing content and those that are empty.

## Facts
- Total observations scanned: 56,063
- Total failed compressions: 1,147
- Recoverable observations (contain content): 665
- Permanently empty observations (no content): 482

## Concepts
- data corruption audit
- memory compression
- state store

## Files
- `/Users/davec/data/agentmemory/data/state_store.db/mem%3Aobs%3A*.bin`

_Importance: 5 · Confidence: 1_
