---
type: CommandRun
title: Explore BetterTouchTool SQLite database schema
description: Listed tables in BTT Core Data store
resource: agentmemory://observation/obs_mwclx1v1_b9169814dad7
tags: ["Core Data SQLite schema", "BetterTouchTool database", "commandrun"]
timestamp: 2026-11-11T21:04:12.970267+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 5
confidence: 1
---
# Summary

Explored the BetterTouchTool database schema by listing tables in its SQLite store. The Z-prefixed table names confirm this is an Apple Core Data database, which is important for understanding how to query or modify BTT data programmatically.

## Facts
- Command ran in /Users/davec/Library/Application Support/BetterTouchTool
- Database file: btt_data_store.version_6_954_build_2026101902
- Tables found: ZBTTBASEENTITY, Z_5BELONGSTOAPPS, Z_PRIMARYKEY, Z_2APPS_GESTURES, Z_METADATA, Z_2BELONGSTOPRESETS, Z_MODELCACHE
- Z-prefixed table names indicate an Apple Core Data SQLite store
- Exit code 0, no error

## Concepts
- Core Data SQLite schema
- BetterTouchTool database

## Files
- `/Users/davec/Library/Application Support/BetterTouchTool/btt_data_store.version_6_954_build_2026101902`

_Importance: 5 · Confidence: 1_
