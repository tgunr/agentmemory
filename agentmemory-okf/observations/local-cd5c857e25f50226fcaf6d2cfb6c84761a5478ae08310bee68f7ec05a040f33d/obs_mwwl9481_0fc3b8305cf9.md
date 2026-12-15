---
type: file_edit
title: Implement project nesting menu
description: Adding 'Move under' functionality to the project context menu
resource: agentmemory://observation/obs_mwwl9481_0fc3b8305cf9
tags: ["React component", "Tree structure", "Context menu", "Project nesting", "State management", "file_edit"]
timestamp: 2026-11-25T20:40:59.809634+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 6
confidence: 1
---
# Summary

The user implemented a "Move under" feature in the project sidebar menu. This allows users to nest projects under other projects, including an option to move them back to the top level, while preventing circular dependencies or invalid nesting via `projectSubtreeIds`.

## Facts
- Added `notifyError` to imports from `@/store/notifications`
- Added `setProjectParent` to imports from `@/store/projects`
- Imported `nestProjects` and `projectSubtreeIds` from `./model`
- Implemented `MoveUnderSubmenu` component to allow re-parenting projects
- Added `canNest` utility to determine if a project can be moved based on `isAuto` and `connectionId` status
- Integrated the new submenu into the existing dropdown menu kit

## Concepts
- React component
- Tree structure
- Context menu
- Project nesting
- State management

## Files
- `app/chat/sidebar/projects/project-menu.tsx`

_Importance: 6 · Confidence: 1_
