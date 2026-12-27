---
type: CommandRun
title: Search for projects.changed handling in desktop and gateway code
description: Grep of ~/.hermes/hermes-agent for projects.changed across Python, TypeScript, and TSX sources
resource: agentmemory://observation/obs_mxyhkc5a_6ad5ba3b9e9c
tags: ["projects.changed event", "change watcher", "gateway contract payload", "live sync store", "scoped connectionId profile updates", "commandrun"]
timestamp: 2026-12-22T09:12:59.518945+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 4
confidence: 1
---
# Summary

The search located multiple places where projects.changed is consumed or defined across the desktop webapp and shared gateway contract. This establishes the event flow from change watcher through gateway payload, store tick, and desktop sync logic, useful for tracing project database movement handling.

## Facts
- Command ran in /Users/davec/.hermes/hermes-agent and returned exit code 0 in about 24001 ms.
- Search excluded test files, node_modules, and .kilo directories, and limited output with head -20.
- Desktop portal sync code records only (connectionId, profile) owners affected by a projects.changed notice in .build/webapp-workspace/apps/desktop/src/app/chat/sidebar/portal/use-sync-portal-backend-projects.ts around lines 73 and 132.
- Gateway event lifecycle maps projects.changed and sessions.changed, including handling at .build/webapp-workspace/apps/desktop/src/app/session/hooks/use-message-stream/gateway-event/lifecycle.ts lines 116, 140, 149, and 224.
- live-sync store defines scoped projects.changed metadata with $projectsChangeTick and applies notices to connectionId/profile at lines 18, 96, 480, and 523 in .build/webapp-workspace/apps/desktop/src/store/live-sync.ts.
- Generated gateway contract types projects.changed as ProjectsChangedPayload in .build/webapp-workspace/apps/shared/src/gateway-contract.generated.ts lines 6882, 8060, and 8180.
- Background sync code notes that projects.db may move from a CLI hermes projects create or another actor at .build/webapp-workspace/apps/desktop/src/app/contrib/hooks/use-background-sync.ts line 1589.
- Change watcher tests in tests/tui_gateway/test_change_watcher.py cover projects.db move broadcasts, served profile moves, and empty projects WAL not broadcasting projects.changed around lines 166-203.

## Concepts
- projects.changed event
- change watcher
- gateway contract payload
- live sync store
- scoped connectionId profile updates

## Files
- `.build/webapp-workspace/apps/desktop/src/app/chat/sidebar/portal/use-sync-portal-backend-projects.ts`
- `.build/webapp-workspace/apps/desktop/src/app/session/hooks/use-message-stream/gateway-event/lifecycle.ts`
- `.build/webapp-workspace/apps/desktop/src/store/live-sync.ts`
- `.build/webapp-workspace/apps/desktop/src/app/contrib/hooks/use-background-sync.ts`
- `.build/webapp-workspace/apps/shared/src/gateway-contract.generated.ts`
- `tests/tui_gateway/test_change_watcher.py`

_Importance: 4 · Confidence: 1_
