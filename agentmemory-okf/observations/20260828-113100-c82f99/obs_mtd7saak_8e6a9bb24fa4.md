---
type: CommandRun
title: Queried cc profile sessions from state.db
description: Recent sessions and CarltonCrafted cwd matches
resource: agentmemory://observation/obs_mtd7saak_8e6a9bb24fa4
tags: ["sqlite session history", "CarltonCrafted project", "commandrun"]
timestamp: 2026-08-28T17:17:15.162908+00:00
source: agentmemory
session_id: 20260828_113100_c82f99
importance: 2
confidence: 1
---
# Summary

Ran two sqlite queries against the cc profile state database to list recent sessions and find any sessions tied to the CarltonCrafted project directory. Two sessions matched the CarltonCrafted cwd, including a recent "List /projects contents" session and an older "Create Love State UV Project" session. No modifications were made.

## Facts
- Queried ~/.hermes/profiles/cc/state.db for recent cc profile sessions ordered by started_at
- Most recent cc session: 20260828_113100_c82f99, cwd /Volumes/projects/CarltonCrafted, title "List /projects contents", started 2026-08-28 11:31:34
- Other recent sessions include Epoxy project work (2026-08-27, 2026-08-07, 2026-08-06) and /Volumes/davec sessions
- Sessions with cwd under /Volumes/projects/CarltonCrafted: 20260828_113100_c82f99 (2026-08-28) and 20260704_044335_7ca7c7 (2026-07-04, title "Create Love State UV Project")
- No errors; exit code 0

## Concepts
- sqlite session history
- CarltonCrafted project

## Files
- `~/.hermes/profiles/cc/state.db`

_Importance: 2 · Confidence: 1_
