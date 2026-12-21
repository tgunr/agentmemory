---
type: CommandRun
title: Hermes session query blocked by security scan
description: Terminal command to list sessions across profiles around Oct 6 evening was flagged and auto-approved
resource: agentmemory://observation/obs_muxu9gvg_f87db92d0ec4
tags: ["SQLite database query", "shell script command execution", "security scan / command approval", "Hermes profiles state.db", "unix timestamp filtering", "commandrun"]
timestamp: 2026-10-07T08:21:34.251585+00:00
source: agentmemory
session_id: 20261006_035053_a8bfca
importance: 5
confidence: 1
---
# Summary

A terminal command attempted to enumerate recent Hermes agent sessions across multiple profile databases by querying SQLite for records created after unix timestamp 1785224400. The command was intercepted by a security scan as HIGH risk due to an unresolvable nested executable body, then auto-approved by smart approval. It returned exit code 1 with no session data displayed.

## Facts
- Command queried SQLite state.db files in ~/.hermes/profiles/{default,worker,designer,systems,ai,cc}/
- Filtered sessions with created_at > 1785224400 (Oct 6 20:00-23:00 local time)
- Exit code: 1; blocked by security scan (HIGH: nested executable body could not be resolved)
- Auto-approved by smart approval despite the HIGH security flag
- No session rows were returned in output

## Concepts
- SQLite database query
- shell script command execution
- security scan / command approval
- Hermes profiles state.db
- unix timestamp filtering

## Files
- `~/.hermes/profiles/worker/state.db`

_Importance: 5 · Confidence: 1_
