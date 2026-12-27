---
type: CommandRun
title: npm test on clean tree reveals 16 pre-existing failures
description: Stashed local server.ts change to isolate whether failures are pre-existing
resource: agentmemory://observation/obs_mrtpxri1_14d9a0750767
tags: ["pre-existing test failures", "git stash isolation", "test regression triage", "commandrun"]
timestamp: 2026-07-20T21:10:17.973444+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 6
confidence: 1
---
# Summary

Ran the full test suite twice to determine whether current failures stem from the uncommitted src/viewer/server.ts edit. Stashing that edit and re-running produced the identical 16 failures, confirming they are pre-existing and not caused by the change. The server.ts modification is now sitting in the stash and will need to be restored with git stash pop before continuing work.

## Facts
- Only modified file before stash: src/viewer/server.ts
- With local change present: 16 failing tests across 7 test files
- After git stash (clean tree): identical 16 failures across same 7 files (7 failed test files, 124 passed)
- Failing tests: api-livez-flags (4), consistency (1), context-slots (1), embedding-provider (7), fetch-timeout (1), hermes-sessions (file-level), viewer-session-id (1)
- Failures are pre-existing and unrelated to the server.ts change
- Local server.ts change is now stashed as WIP on main (423350b)

## Concepts
- pre-existing test failures
- git stash isolation
- test regression triage

## Files
- `src/viewer/server.ts`

_Importance: 6 · Confidence: 1_
