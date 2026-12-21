---
type: CommandRun
title: Counted Hermes sessions by cwd; /Volumes/davec owned by default profile
description: SQLite queries against /Users/davec/.hermes/state.db sessions table
resource: agentmemory://observation/obs_mtf78cvu_0b8048fa1a8b
tags: ["SQLite session store", "cwd grouping query", "profile_name ownership", "external volume path /Volumes/davec", "commandrun"]
timestamp: 2026-08-30T02:37:17.751589+00:00
source: agentmemory
session_id: 20260829_204054_cf307e
importance: 3
confidence: 1
---
# Summary

Investigated how Hermes sessions are distributed between the external volume path /Volumes/davec and the home path /Users/davec. The /Users/davec group dominates (160), while /Volumes/davec holds 76 plus 4 under /Volumes/davec/Work/tiltpal. Nearly all /Volumes/davec sessions belong to the `default` profile, with a single session having a blank profile_name.

## Facts
- DB: /Users/davec/.hermes/state.db, table `sessions`, column `cwd`
- cwd = /Users/davec : 160 sessions
- cwd LIKE '/Users/davec/%' : 7 sessions
- cwd = /Volumes/davec : 76 sessions
- cwd LIKE '/Volumes/davec/%' : 4 sessions
- Top cwd groups: /Users/davec (160), /Volumes/davec (76), /Volumes/davec/Work/tiltpal (4)
- Singletons (1 each): /Users/davec/usr/bin, /Users/davec/projects/UV/Love State, /Users/davec/Work/openwarp, /Users/davec/Factor, /Users/davec/.joe, /Users/davec/.hermes/hermes-agent, /Users/davec/.hermes
- Profiles owning /Volumes/davec sessions: default = 79, empty/NULL profile_name = 1
- Command grep filter for 'davec' hid non-matching cwds (e.g. /Users/Home) from grouped output

## Concepts
- SQLite session store
- cwd grouping query
- profile_name ownership
- external volume path /Volumes/davec

## Files
- `/Users/davec/.hermes/state.db`

_Importance: 3 · Confidence: 1_
