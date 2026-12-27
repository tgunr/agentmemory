---
type: CommandRun
title: Query Hermes profile session databases for recent sessions
description: Checked 6 profile DBs for sessions with messages after 2026-10-06 12:00
resource: agentmemory://observation/obs_muxu9wd5_91d5a5884f08
tags: ["SQLite session query", "Hermes profile databases", "commandrun"]
timestamp: 2026-10-07T08:21:54.328317+00:00
source: agentmemory
session_id: 20261006_035053_a8bfca
importance: 2
confidence: 1
---
# Summary

A maintenance query scanned all six Hermes profile SQLite databases for sessions whose latest message timestamp exceeds the cutoff. It completed successfully but returned no rows, indicating no recent activity across those profiles since the cutoff.

## Facts
- Command queried sqlite state.db for profiles: default, worker, designer, systems, ai, cc
- Cutoff timestamp: 2026-10-06 12:00 (epoch derived via time.mktime)
- Exit code 0, no stdout output: no matching sessions found (or no profile databases present)
- No errors printed, so database access succeeded where applicable

## Concepts
- SQLite session query
- Hermes profile databases

## Files
- `~/.hermes/profiles/default/state.db`
- `~/.hermes/profiles/worker/state.db`
- `~/.hermes/profiles/designer/state.db`
- `~/.hermes/profiles/systems/state.db`
- `~/.hermes/profiles/ai/state.db`
- `~/.hermes/profiles/cc/state.db`

_Importance: 2 · Confidence: 1_
