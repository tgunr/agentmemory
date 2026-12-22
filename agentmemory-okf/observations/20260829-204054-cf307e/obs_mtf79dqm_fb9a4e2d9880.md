---
type: CommandRun
title: Verify session migration and leftover hardcoded paths
description: Ran from /Users/davec/.hermes to check state after moving sessions
resource: agentmemory://observation/obs_mtf79dqm_fb9a4e2d9880
tags: ["SQLite database query", "path migration", "session state cleanup", "commandrun"]
timestamp: 2026-08-30T02:38:05.512380+00:00
source: agentmemory
session_id: 20260829_204054_cf307e
importance: 5
confidence: 1
---
# Summary

Ran post-migration verification queries to check session cwd distribution, search for hardcoded /Volumes/davec references in project registries, and count messages still attached to moved sessions. Results show incomplete cleanup: a project registry still contains the old path, and tens of thousands of messages remain tied to sessions under the previous location.

## Facts
- Top session cwd distribution: /Volumes/AI has 480 sessions, /Users/davec has 236 sessions
- profiles/develop/projects.db still hardcodes /Volumes/davec
- 55,010 messages remain attached to sessions with cwd=/Users/davec
- All commands completed with exit code 0

## Concepts
- SQLite database query
- path migration
- session state cleanup

## Files
- `/Users/davec/.hermes/state.db`
- `profiles/develop/projects.db`

_Importance: 5 · Confidence: 1_
