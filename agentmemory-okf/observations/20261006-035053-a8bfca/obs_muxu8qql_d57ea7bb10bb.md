---
type: CommandRun
title: SQLite query of Hermes session databases failed
description: Searched ~/.hermes/profiles/{worker,designer,systems}/state.db for session 20261002_123436_10d91e and FTS terms
resource: agentmemory://observation/obs_muxu8qql_d57ea7bb10bb
tags: ["SQLite database", "full-text search", "Hermes profiles", "session management", "commandrun"]
timestamp: 2026-10-07T08:21:00.380131+00:00
source: agentmemory
session_id: 20261006_035053_a8bfca
importance: 2
confidence: 1
---
# Summary

The agent queried the Hermes worker state database for a specific session and then attempted full-text searches across three profile databases (worker, designer, systems). The session row was found but empty, and the FTS loop errored out because head -0 is not valid, causing the whole command to exit with code 1.

## Facts
- Session id 20261002_123436_10d91e exists in worker/state.db but display_name and origin_json are empty
- FTS search loop for messages matching 'quick edit' OR rapid OR chipped ran against worker, designer, systems databases
- Command failed with exit code 1 because head -0 is illegal on this system (BSD/macOS head does not accept -0)
- Tables involved: sessions, messages, messages_fts

## Concepts
- SQLite database
- full-text search
- Hermes profiles
- session management

## Files
- `~/.hermes/profiles/worker/state.db`
- `~/.hermes/profiles/designer/state.db`
- `~/.hermes/profiles/systems/state.db`

_Importance: 2 · Confidence: 1_
