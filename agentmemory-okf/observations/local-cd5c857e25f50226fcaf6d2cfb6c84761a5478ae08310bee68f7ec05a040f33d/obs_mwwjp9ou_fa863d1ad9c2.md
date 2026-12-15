---
type: CommandRun
title: Run Vitest integration tests in desktop app
description: Running specific sidebar and shell tests in a temporary worktree
resource: agentmemory://observation/obs_mwwjp9ou_fa863d1ad9c2
tags: ["Vitest integration tests", "git worktree", "pnpm recursive execution", "playwright/testing environment", "commandrun"]
timestamp: 2026-11-25T19:57:34.158388+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 5
confidence: 1
---
# Summary

The agent attempted to run a subset of Vitest integration tests within a temporary worktree to verify recent changes. The command failed during the pnpm execution phase, indicating an issue with the recursive execution or the test run itself.

## Facts
- Command executed in a detached git worktree at /Users/davec/.hermes/cache/scratch/hier-verify
- Tests targeted: chat-sidebar.integration.test.tsx, gateway-groups-drag.test.tsx, and files in src/app/chat/sidebar/projects and src/app/shell
- Environment used node-26.12.1-darwin-arm64 via pnpm
- Resulted in error: ERR_PNPM_RECURSIVE_EXEC_FIRST_FAIL

## Concepts
- Vitest integration tests
- git worktree
- pnpm recursive execution
- playwright/testing environment

## Files
- `/Users/davec/.hermes/cache/scratch/hier-verify/apps/desktop/src/app/chat/sidebar/chat-sidebar.integration.test.tsx`
- `/Users/davec/.hermes/cache/scratch/hier-verify/apps/desktop/src/app/chat/sidebar/gateway-groups-drag.test.tsx`

_Importance: 5 · Confidence: 1_
