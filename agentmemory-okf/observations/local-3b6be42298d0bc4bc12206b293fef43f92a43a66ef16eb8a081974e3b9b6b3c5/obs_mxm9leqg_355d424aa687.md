---
type: CommandRun
title: Deadline pattern search in Electron backend startup code
description: Searched electron/*.ts for deadline, bootDeadline, and related terms
resource: agentmemory://observation/obs_mxm9leqg_355d424aa687
tags: ["deadline pattern", "Electron backend startup", "timeout", "grace period", "commandrun"]
timestamp: 2026-12-13T19:56:38.488447+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

A terminal grep command searched Electron TypeScript source files for deadline-related patterns to understand backend startup timeout behavior. The results reveal a multi-layered deadline system covering app installer checks, backend health checks, orphan reaping, and backend ready state with a 45-second floor for first-boot scenarios.

## Facts
- Command ran in ~/.hermes/hermes-agent/apps/desktop
- Found deadline logic in electron/appinstaller-checker.ts (timeoutMs setTimeout, deadlineResult)
- Found deadline logic in electron/backend-health.ts (45-60s first-boot deadline, deadline loop)
- Found deadline logic in electron/backend-ownership.ts (reapDeadlineMs, REAP_ORPHANS_DEADLINE_MS)
- Found deadline logic in electron/backend-ready.ts (45s deadline kills healthy-but-starting backend, GRACE re-arming)
- Search excluded test files and returned 20 lines across 4 source files

## Concepts
- deadline pattern
- Electron backend startup
- timeout
- grace period

## Files
- `electron/appinstaller-checker.ts`
- `electron/backend-health.ts`
- `electron/backend-ownership.ts`
- `electron/backend-ready.ts`

_Importance: 5 · Confidence: 1_
