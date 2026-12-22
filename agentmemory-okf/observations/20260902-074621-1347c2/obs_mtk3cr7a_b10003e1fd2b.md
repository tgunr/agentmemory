---
type: CommandRun
title: Git merge conflict markers found in session hook files
description: Searched for conflict markers in two TypeScript files in use-session-actions
resource: agentmemory://observation/obs_mtk3cr7a_b10003e1fd2b
tags: ["git merge conflict", "conflict markers", "use-session-actions", "TypeScript", "commandrun"]
timestamp: 2026-09-02T12:47:35.345695+00:00
source: agentmemory
session_id: 20260902_074621_1347c2
importance: 5
confidence: 1
---
# Summary

A terminal grep command identified unresolved git merge conflict markers in two TypeScript files within the session actions hooks directory. Both files contain standard conflict markers (<<<<<<<, =======, >>>>>>) indicating an incomplete merge or rebase between HEAD and origin/main that requires manual resolution.

## Facts
- utils.ts contains conflict markers at line 847 (<<<<<<< HEAD), line 850 (=======), line 917 (>>>>>> origin/main)
- resolve-stored-session.test.ts contains conflict markers at line 6 (<<<<<<< HEAD), line 8 (=======), line 11 (>>>>>> origin/main)
- Both files are located in apps/desktop/src/app/session/hooks/use-session-actions/
- Conflicts represent an unresolved merge between HEAD and origin/main branches

## Concepts
- git merge conflict
- conflict markers
- use-session-actions
- TypeScript

## Files
- `apps/desktop/src/app/session/hooks/use-session-actions/utils.ts`
- `apps/desktop/src/app/session/hooks/use-session-actions/resolve-stored-session.test.ts`

_Importance: 5 · Confidence: 1_
