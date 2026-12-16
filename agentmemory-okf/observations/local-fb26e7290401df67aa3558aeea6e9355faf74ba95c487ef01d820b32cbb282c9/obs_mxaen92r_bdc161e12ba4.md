---
type: Search
title: Search for project nesting logic
description: Searching codebase for references to project nesting and hierarchies
resource: agentmemory://observation/obs_mxaen92r_bdc161e12ba4
tags: ["project nesting", "hierarchical data structures", "state management", "tree traversal", "search"]
timestamp: 2026-12-05T12:44:48.435323+00:00
source: agentmemory
session_id: local-fb26e7290401df67aa3558aeea6e9355faf74ba95c487ef01d820b32cbb282c9
importance: 4
confidence: 1
---
# Summary

The search identified several files related to how projects are nested within each other. This includes state management in the store and UI logic in the sidebar components, providing a map of where hierarchy rules are enforced.

## Facts
- Found 8 matches for the pattern "project.*nest|nesting.*project"
- Logic for project nesting appears to be distributed across store (pane-focus.ts, projects.ts) and sidebar components (project-dialog.tsx, project-menu.test.tsx)
- projects.ts line 1337 specifically mentions rejecting nesting under the project itself or its descendants
- app/chat/sidebar/projects/model.ts contains logic for retrieving IDs of projects nested at any depth

## Concepts
- project nesting
- hierarchical data structures
- state management
- tree traversal

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/pane-focus.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/project-dialog.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/model.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/project-menu.test.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/workspace-groups.test.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/right-sidebar/files/ipc.ts`

_Importance: 4 · Confidence: 1_
