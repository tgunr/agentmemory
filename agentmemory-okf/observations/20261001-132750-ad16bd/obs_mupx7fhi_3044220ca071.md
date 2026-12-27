---
type: CommandRun
title: SQLite data migration from dev to default state database
description: Migrated session_model_usage and re-stamped sessions with Develop cwd
resource: agentmemory://observation/obs_mupx7fhi_3044220ca071
tags: ["SQLite data migration", "session_model_usage backfill", "session re-stamping", "FTS full-text search verification", "commandrun"]
timestamp: 2026-10-01T19:21:48.579378+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 6
confidence: 1
---
# Summary

A Python script migrated session_model_usage rows from the development SQLite state database into the default state database, then updated 56 sessions to point their cwd to /Users/davec/projects/Develop with profile_name='default'. Verification confirmed no orphan messages, all 142375 distinct message IDs remain intact, and 411 FTS-indexed messages match 'classification'. The migration completed successfully in 0.03 seconds.

## Facts
- Source DB: /Users/davec/.hermes/profiles/develop/state.db
- Destination DB: /Users/davec/.hermes/state.db
- Migrated 50 session_model_usage rows with model defaulting to 'kilo-auto/efficient' when null
- Re-stamped 56 sessions with cwd=/Users/davec/projects/Develop and profile_name='default'
- Verification: 56 sessions with Develop cwd, 3785 messages, 0 orphan messages, 142375/142375 distinct msg ids intact
- FTS searchable count for 'classification': 411
- Execution: success, exit_code 0, 0.03 seconds

## Concepts
- SQLite data migration
- session_model_usage backfill
- session re-stamping
- FTS full-text search verification

## Files
- `/Users/davec/.hermes/profiles/develop/state.db`
- `/Users/davec/.hermes/state.db`

_Importance: 6 · Confidence: 1_
