---
type: file_edit
title: Refactor project hierarchy menu generation
description: Replacing inline map logic with a helper function in use-statusbar-items.tsx
resource: agentmemory://observation/obs_mwvbacp8_954d1577e3d7
tags: ["React hooks", "refactoring", "component abstraction", "file_edit"]
timestamp: 2026-11-24T23:14:15.116556+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 5
confidence: 1
---
# Summary

The code in use-statusbar-items.tsx was refactored to delegate the complex logic of building project hierarchy menu items to a dedicated helper function. This simplifies the hook and improves maintainability by centralizing the menu item construction logic.

## Facts
- Removed inline projectTree.map logic that generated Codicon-based menu items.
- Introduced buildProjectHierarchyMenuItems helper function to handle menu item creation.
- The new helper accepts projectTree, currentProjectId, enterProject, and copy as arguments.

## Concepts
- React hooks
- refactoring
- component abstraction

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 5 · Confidence: 1_
