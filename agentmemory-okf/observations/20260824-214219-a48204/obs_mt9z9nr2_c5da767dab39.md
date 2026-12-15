---
type: CommandRun
title: Transfer session to profile
description: Migrating SQLite session data between databases
resource: agentmemory://observation/obs_mt9z9nr2_c5da767dab39
tags: ["SQLite migration", "FTS (Full Text Search)", "database profile isolation", "data transfer", "commandrun"]
timestamp: 2026-08-26T10:55:30.683853+00:00
source: agentmemory
session_id: 20260824_214219_a48204
importance: 5
confidence: 1
---
# Summary

A Python script was executed to migrate a specific user session and its associated messages from the global state database to a specific profile database ('ai'). The script handles column mapping, JSON default values for config columns, and FTS index reconstruction.

## Facts
- Session ID: 20260826_035235_b6afaf
- Transferred 739 messages
- Source DB: ~/.hermes/state.db
- Target DB: ~/.hermes/profiles/ai/state.db
- FTS (Full Text Search) indexes were rebuilt in the target database

## Concepts
- SQLite migration
- FTS (Full Text Search)
- database profile isolation
- data transfer

## Files
- `~/.hermes/state.db`
- `~/.hermes/profiles/ai/state.db`

_Importance: 5 · Confidence: 1_
