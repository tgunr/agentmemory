---
type: CommandRun
title: Query session existence across Hermes profiles
description: Checking session ID '20261021_072819_f04629' in SQLite state databases
resource: agentmemory://observation/obs_mxm9qnxy_262fa636c3a0
tags: ["SQLite", "profile management", "state database", "Hermes profiles", "commandrun"]
timestamp: 2026-12-13T20:00:43.702088+00:00
source: agentmemory
session_id: local-55d3234fa48db6d28adcd0ebcb955e51b7abbef55dd327698d1d3ae5493c9c06
importance: 3
confidence: 1
---
# Summary

The user executed a shell loop to query multiple SQLite state databases within the Hermes profile directory. This was done to locate which specific profile contains the session record for the given ID.

## Facts
- Command iterated through profiles: ai, cc, default, designer, ollama, systems, worker
- Database path template: ~/.hermes/profiles/$p/state.db
- The session '20261021_072819_f04629' was found only in the 'systems' profile
- All other profiles returned a count of 0

## Concepts
- SQLite
- profile management
- state database
- Hermes profiles

## Files
- `~/.hermes/profiles/systems/state.db`

_Importance: 3 · Confidence: 1_
