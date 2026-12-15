---
type: CommandRun
title: Search for projects picker tests
description: Grep results from use-statusbar-items.test.tsx
resource: agentmemory://observation/obs_mwwjqhfr_062c350d566c
tags: ["unit testing", "status bar", "project scope", "React testing", "commandrun"]
timestamp: 2026-11-25T19:58:30.855636+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 3
confidence: 1
---
# Summary

The user searched for the 'projects picker' test block within the statusbar items test file. This reveals the behavior of the project selection logic in the status bar, specifically how it reacts to changes in project tree, active project, and scope.

## Facts
- The test suite 'projects picker' covers logic for status bar items related to project selection.
- Tests verify visibility when the project tree is empty.
- Tests verify label updates based on $activeProjectId and $projectScope.
- Tests verify that the 'projects-all' menu item appears when a specific project scope is set.
- Tests verify that selecting a menu row updates the $projectScope.

## Concepts
- unit testing
- status bar
- project scope
- React testing

## Files
- `src/app/shell/hooks/use-statusbar-items.test.tsx`

_Importance: 3 · Confidence: 1_
