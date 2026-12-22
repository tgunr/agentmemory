---
type: CommandRun
title: Queried BetterTouchTool SQLite database schema
description: Inspected ZBTTBASEENTITY table structure via sqlite3 pragma
resource: agentmemory://observation/obs_mwclx5nd_8f4556d89a7a
tags: ["SQLite database schema inspection", "BetterTouchTool data model", "Core Data Z_ prefix naming convention", "commandrun"]
timestamp: 2026-11-11T21:04:17.878351+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 5
confidence: 1
---
# Summary

Ran sqlite3 against the BetterTouchTool data store to inspect the ZBTTBASEENTITY table schema. The output reveals a large Core Data-generated table with 123+ columns covering triggers, gestures, actions, modifiers, and UI settings. This is investigative work to understand BTT's underlying data model.

## Facts
- Command: cd ~/Library/Application\ Support/BetterTouchTool; DB=btt_data_store.version_6_954_build_2026101902; sqlite3 "$DB" "pragma table_info(ZBTTBASEENTITY)"
- Database file: btt_data_store.version_6_954_build_2026101902
- Table: ZBTTBASEENTITY (Core Data style schema with Z_ prefixed columns)
- Output truncated at column 123 (ZACTI...), columns include Z_PK, Z_ENT, Z_OPT, ZACTION, ZKEYCODE, ZMODIFIERKEYS, ZBELONGSTOAPP, ZBELONGSTOPRESET, and many others
- Column types observed: INTEGER, FLOAT, TIMESTAMP

## Concepts
- SQLite database schema inspection
- BetterTouchTool data model
- Core Data Z_ prefix naming convention

## Files
- `~/Library/Application Support/BetterTouchTool/btt_data_store.version_6_954_build_2026101902`

_Importance: 5 · Confidence: 1_
