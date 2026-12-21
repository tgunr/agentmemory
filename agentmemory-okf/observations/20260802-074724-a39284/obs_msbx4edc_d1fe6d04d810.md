---
type: CommandRun
title: Inspect Hermes session DBs across profiles
description: terminal check of ~/.hermes/profiles/*/sessions and ~/.hermes/sessions for SQLite stores
resource: agentmemory://observation/obs_msbx4edc_d1fe6d04d810
tags: ["Hermes agent profiles", "SQLite sessions database", "request_dump JSON files", "session storage layout", "commandrun"]
timestamp: 2026-08-02T14:51:16.027350+00:00
source: agentmemory
session_id: 20260802_074724_a39284
importance: 3
confidence: 1
---
# Summary

A diagnostic terminal command probed where the local agent stores session data by scanning profile session directories and the default ~/.hermes/sessions folder. No per-profile SQLite databases were found; only request dump JSON files exist in the default sessions directory, so the expected session storage location is not where the agent's local profile would place it.

## Facts
- Loop over ~/.hermes/profiles/*/sessions printed no sessions.db files, indicating no per-profile SQLite session databases exist in that layout.
- ~/.hermes/sessions/ contains only request_dump_*.json files (e.g. request_dump_01ee7c61f99f_20260730_223131_880806.json, 367200 bytes, dated 2026-07-30), not a sessions.db.
- ~/.hermes/profiles/ai/sessions/sessions.db does not exist, so the local session cannot be mapped to the "ai" profile via that path.
- The command exited with code 1 because the final ls/sqlite3 check failed.

## Concepts
- Hermes agent profiles
- SQLite sessions database
- request_dump JSON files
- session storage layout

## Files
- `~/.hermes/sessions/`
- `~/.hermes/profiles/ai/sessions/`

_Importance: 3 · Confidence: 1_
