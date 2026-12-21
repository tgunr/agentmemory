---
type: CommandRun
title: Inspected session table schemas across Hermes profile databases
description: Ran sqlite3 schema check and Python query over ~/.hermes/profiles/{default,worker,designer,systems,ai,cc}/state.db
resource: agentmemory://observation/obs_muxu9kwb_4689005b957c
tags: ["SQLite schema introspection", "Hermes profile state database", "session table schema", "commandrun"]
timestamp: 2026-10-07T08:21:39.465782+00:00
source: agentmemory
session_id: 20261006_035053_a8bfca
importance: 4
confidence: 1
---
# Summary

Investigated timestamp columns in session tables across multiple Hermes profile databases to find recently created sessions. The script found no created_at or created columns in any profile, so it printed column lists instead of session rows. This reveals schema inconsistency across profiles: default lacks timestamps entirely, while systems/ai/cc use started_at/ended_at.

## Facts
- Command queried six profile databases for sessions created after 2026-10-06 19:00 using created_at or created timestamp columns
- None of the sessions tables contain a created_at or created column, so no rows were returned
- default schema cols: id, source, user_id, session_key, chat_id, chat_type, thread_id, display_name, origin_json, expiry_finalized, model, model_config, system_prompt, system_prompt_hash
- worker and designer schemas include created_source but no timestamp column
- systems, ai, and cc schemas include started_at and ended_at but no created_at/created column
- Exit code 0; no errors encountered

## Concepts
- SQLite schema introspection
- Hermes profile state database
- session table schema

## Files
- `~/.hermes/profiles/default/state.db`
- `~/.hermes/profiles/worker/state.db`
- `~/.hermes/profiles/designer/state.db`
- `~/.hermes/profiles/systems/state.db`
- `~/.hermes/profiles/ai/state.db`
- `~/.hermes/profiles/cc/state.db`

_Importance: 4 · Confidence: 1_
