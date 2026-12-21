---
type: CommandRun
title: Read project picker tests in use-statusbar-items.test.tsx
description: Ran sed lines 520-600 and grep for store mock in shell hooks test file
resource: agentmemory://observation/obs_mwi3d23y_73775d0ebaf0
tags: ["Zustand store testing", "status bar items", "projects picker", "React component testing", "vitest", "commandrun"]
timestamp: 2026-11-15T17:11:24.138045+00:00
source: agentmemory
session_id: local-239b6a373b9f92d4ebaaaf727b1877f6ec9c3a0f72eeba2184fd3243dc426e32
importance: 3
confidence: 1
---
# Summary

Inspected lines 520-600 of the status bar items test file to review project picker test coverage. The tests cover visibility rules, active project naming, scope precedence over the active pointer, and menu-driven project selection using Zustand-like stores ($projectTree, $activeProjectId, $projectScope).

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.test.tsx
- Output shows a 'projects picker' describe block testing status bar project menu behavior
- Test tree includes projects: __no_project__ (Home), p_web (WebSite), p_factor (Factor)
- Tests verify hidden state when tree is empty, active project labeling, scope outranking active pointer, and 'projects-all' menu item
- beforeEach resets $projectScope to ALL_PROJECTS, $activeProjectId to null, $projectTree to []
- afterEach clears $projectTree, $activeProjectId, and resets $projectScope to ALL_PROJECTS
- Global usage afterEach resets $currentUsage and $sessionStates
- Grep for vi.mock('@/store/projects') output was not visible in returned results

## Concepts
- Zustand store testing
- status bar items
- projects picker
- React component testing
- vitest

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.test.tsx`

_Importance: 3 · Confidence: 1_
