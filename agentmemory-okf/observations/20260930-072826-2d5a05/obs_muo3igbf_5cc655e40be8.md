---
type: CommandRun
title: Git commit blocked by Tirith security scan
description: Attempted to commit session-context store changes in hermes-agent desktop app
resource: agentmemory://observation/obs_muo3igbf_5cc655e40be8
tags: ["git commit", "security scan", "session context store", "vitest", "desktop app", "commandrun"]
timestamp: 2026-09-30T12:42:48.216625+00:00
source: agentmemory
session_id: 20260930_072826_2d5a05
importance: 5
confidence: 1
---
# Summary

A terminal command to git add and commit the session-context store files was blocked by the Tirith security scanner because it could not prove the complete executable body of the nested shell command. No changes were committed; the commit message and test coverage details were captured from the blocked command input.

## Facts
- Command blocked with exit_code -1 and status "blocked" by Tirith security scan
- Security reason: nested executable body could not be resolved; nested command analysis incomplete
- Target files: apps/desktop/src/store/session-context.ts and apps/desktop/src/store/session-context.test.ts
- Commit message: feat(desktop): add session-context store for gateway/profile/project
- Feature described: $sessionContext / useSessionContext read model combining $connection, connections registry, $activeGatewayProfile, $projectScope, $projectTree
- switchProject() validates against project tree before state changes; rejects unknown ids and backends without projects.* RPC surface
- 10 vitest tests cover boot-window degradation, legacy-topology label fallback, loading/unavailable states, and switch rejection branches

## Concepts
- git commit
- security scan
- session context store
- vitest
- desktop app

## Files
- `apps/desktop/src/store/session-context.ts`
- `apps/desktop/src/store/session-context.test.ts`

_Importance: 5 · Confidence: 1_
