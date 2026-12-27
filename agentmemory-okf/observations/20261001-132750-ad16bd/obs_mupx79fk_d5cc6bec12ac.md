---
type: CommandRun
title: Migrated dev sessions and messages to default database
description: Python script copied 56 sessions and 3785 messages from develop profile DB to default state DB with ID offset
resource: agentmemory://observation/obs_mupx79fk_d5cc6bec12ac
tags: ["SQLite database migration", "message ID offset remapping", "title clash resolution", "commandrun"]
timestamp: 2026-10-01T19:21:40.732328+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 5
confidence: 1
---
# Summary

A Python script migrated data from the develop profile SQLite database to the default state database. It created a target project directory with six subfolders, resolved four title clashes by appending "(develop N)" suffixes, inserted 56 sessions with updated cwd and profile fields, and copied 3785 messages with IDs shifted by an offset of 200000 to prevent collisions with existing message IDs.

## Facts
- Source DB: /Users/davec/.hermes/profiles/develop/state.db
- Destination DB: /Users/davec/.hermes/state.db
- Target directory created: /Users/davec/projects/Develop with subfolders CameraGrid, Factor, Leveler, TiltPal, V, VoidBreath
- Message ID offset applied: 200000 (default max msg id was 150960, new max is 203832)
- Migrated 56 sessions and 3785 messages
- 4 session titles were remapped due to clashes (appended " (develop N)" suffixes)
- Session cwd set to target dir, profile_name set to "default"

## Concepts
- SQLite database migration
- message ID offset remapping
- title clash resolution

## Files
- `/Users/davec/.hermes/profiles/develop/state.db`
- `/Users/davec/.hermes/state.db`
- `/Users/davec/projects/Develop`

_Importance: 5 · Confidence: 1_
