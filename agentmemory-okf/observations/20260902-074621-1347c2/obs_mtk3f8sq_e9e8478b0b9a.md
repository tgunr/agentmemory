---
type: CommandRun
title: Verified session-related exports exist on origin/main
description: Ran git show/grep on origin/main to confirm exported session functions in two files
resource: agentmemory://observation/obs_mtk3f8sq_e9e8478b0b9a
tags: ["TypeScript exports", "session management", "git branch comparison", "commandrun"]
timestamp: 2026-09-02T12:49:31.462054+00:00
source: agentmemory
session_id: 20260902_074621_1347c2
importance: 3
confidence: 1
---
# Summary

Executed a terminal command using git show and grep to verify that key session management exports exist on the origin/main branch in both session.ts and utils.ts. All four targeted exports were found at the expected line numbers, confirming the functions are present in the main branch before any local changes are made.

## Facts
- apps/desktop/src/store/session.ts exports getRememberedSessionId at line 134 returning null | string
- apps/desktop/src/store/session.ts exports setRememberedSessionId at line 140 returning void
- apps/desktop/src/store/session.ts exports rememberedSessionProfile at line 224
- apps/desktop/src/app/session/hooks/use-prompt-actions/utils.ts exports isSessionNotFoundError at line 51 returning boolean

## Concepts
- TypeScript exports
- session management
- git branch comparison

## Files
- `apps/desktop/src/store/session.ts`
- `apps/desktop/src/app/session/hooks/use-prompt-actions/utils.ts`

_Importance: 3 · Confidence: 1_
