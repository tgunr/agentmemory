---
type: CommandRun
title: Run ESLint and Vitest for desktop app
description: Verification of linting and specific test suites in apps/desktop
resource: agentmemory://observation/obs_mwwleyua_8aa8944761c9
tags: ["ESLint react-hooks/exhaustive-deps", "Vitest", "React hooks", "Unit testing", "commandrun"]
timestamp: 2026-11-25T20:45:32.770111+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 5
confidence: 1
---
# Summary

The command ran ESLint on changed TypeScript files and executed a subset of Vitest tests. It identified React hook dependency warnings and two failing UI tests related to the ProjectMenu component.

## Facts
- ESLint reported 2 warnings in use-statusbar-items.tsx regarding react-hooks/exhaustive-deps
- Vitest execution resulted in 2 failed tests in src/app/chat/sidebar/projects/project-menu.test.tsx
- Failed test: 'opens the appearance popover through the kebab trigger when anchorRef is absent'
- Failed test: 'archives an explicit project with an Undo toast that restores it'
- Total tests: 2 failed, 751 passed

## Concepts
- ESLint react-hooks/exhaustive-deps
- Vitest
- React hooks
- Unit testing

## Files
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `apps/desktop/src/app/chat/sidebar/projects/project-menu.test.tsx`

_Importance: 5 · Confidence: 1_
