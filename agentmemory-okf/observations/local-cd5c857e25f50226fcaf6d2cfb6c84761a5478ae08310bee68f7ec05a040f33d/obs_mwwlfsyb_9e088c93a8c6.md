---
type: file_edit
title: Update ProjectMenu tests for re-parenting logic
description: Expanding test coverage for project tree manipulation
resource: agentmemory://observation/obs_mwwlfsyb_9e088c93a8c6
tags: ["unit testing", "Vitest", "React Testing Library", "nanostores", "tree data structure", "circular dependency prevention", "file_edit"]
timestamp: 2026-11-25T20:46:11.795940+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 5
confidence: 1
---
# Summary

The agent updated the unit tests for the ProjectMenu component to support new re-parenting functionality. It specifically added logic to ensure that project hierarchies are maintained correctly and that circular nesting is prevented during 'Move under' operations.

## Facts
- Added $projectTree, setProjectParent, and notifyError to imports/mocks in project-menu.test.tsx
- Added new menu items to the test mock: 'Move under', 'Top level', and 'Could not move project'
- Implemented a new test case: 'moves a project under another one, never into its own subtree'
- The test verifies that a project cannot be moved into its own subtree and correctly handles auto-rows/root nodes

## Concepts
- unit testing
- Vitest
- React Testing Library
- nanostores
- tree data structure
- circular dependency prevention

## Files
- `app/chat/sidebar/projects/project-menu.test.tsx`

_Importance: 5 · Confidence: 1_
