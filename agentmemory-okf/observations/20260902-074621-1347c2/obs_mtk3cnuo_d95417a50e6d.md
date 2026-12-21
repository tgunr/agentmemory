---
type: CommandRun
title: Git unmerged files check reveals 2 conflicted files
description: Ran in /Users/davec/.hermes/hermes-agent repository
resource: agentmemory://observation/obs_mtk3cnuo_d95417a50e6d
tags: ["git merge conflicts", "unmerged files", "commandrun"]
timestamp: 2026-09-02T12:47:31.003674+00:00
source: agentmemory
session_id: 20260902_074621_1347c2
importance: 5
confidence: 1
---
# Summary

A terminal command checked the hermes-agent repository for unmerged files using git diff --diff-filter=U. It identified 2 files with unresolved merge conflicts in the session hooks use-session-actions directory: a test file and a utils file. These conflicts need to be resolved before further work can proceed cleanly.

## Facts
- git diff --name-only --diff-filter=U found 2 unmerged files
- Conflicted file: apps/desktop/src/app/session/hooks/use-session-actions/resolve-stored-session.test.ts
- Conflicted file: apps/desktop/src/app/session/hooks/use-session-actions/utils.ts
- Exit code was 0, command completed successfully

## Concepts
- git merge conflicts
- unmerged files

## Files
- `apps/desktop/src/app/session/hooks/use-session-actions/resolve-stored-session.test.ts`
- `apps/desktop/src/app/session/hooks/use-session-actions/utils.ts`

_Importance: 5 · Confidence: 1_
