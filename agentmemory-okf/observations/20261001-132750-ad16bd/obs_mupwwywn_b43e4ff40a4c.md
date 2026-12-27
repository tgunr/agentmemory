---
type: CommandRun
title: Inspected Hermes state databases for default and develop profiles
description: Terminal command queried SQLite databases for session and message counts
resource: agentmemory://observation/obs_mupwwywn_b43e4ff40a4c
tags: ["SQLite database inspection", "Hermes state.db", "profile-based session management", "commandrun"]
timestamp: 2026-10-01T19:13:40.533237+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 4
confidence: 1
---
# Summary

Ran a terminal command to inspect Hermes SQLite state databases, comparing default and develop profiles. The default database is very large (~850MB) with 138k messages across 1,791 sessions, while the develop profile is much smaller with 3,785 messages. CWD distribution in develop shows sessions spread across multiple project directories.

## Facts
- Default state.db at /Users/davec/.hermes/state.db is 849,690,624 bytes
- Default profile has 1,791 sessions
- Default profile messages: IDs 12 to 150,767, total 138,394
- Develop profile messages: IDs 1 to 3,832, total 3,785
- Develop profile sessions grouped by cwd: 29 null, 5 each for three project dirs, 4 for /Volumes/davec, 3 each for /Volumes/projects/Epoxy/Leveler and /Users/davec, 1 each for two others
- Command exit code was 0

## Concepts
- SQLite database inspection
- Hermes state.db
- profile-based session management

## Files
- `/Users/davec/.hermes/state.db`
- `/Users/davec/.hermes/profiles/develop/state.db`

_Importance: 4 · Confidence: 1_
