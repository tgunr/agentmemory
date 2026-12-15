---
type: Search
title: Search for project tree and sidebar grouping patterns
description: Searching codebase for project management and UI grouping logic
resource: agentmemory://observation/obs_mwvb5sc5_f614b17ca7ca
tags: ["Jotai atoms", "State management", "Project tree hierarchy", "Sidebar grouping", "search"]
timestamp: 2026-11-24T23:10:42.101550+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 5
confidence: 1
---
# Summary

The search identifies how the project tree is managed via atoms and how subagents are structured. It reveals the core state management for the sidebar and project hierarchies.

## Facts
- $projectTree is a Jotai atom used for managing the sidebar project hierarchy.
- $projectTree is defined in /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/project-tree.ts.
- SIDEBAR_GROUPING_ORDER is referenced in layout-sidebar-view.test.ts.
- Subagents use a 'parent_id' property for hierarchical relationships.

## Concepts
- Jotai atoms
- State management
- Project tree hierarchy
- Sidebar grouping

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/project-tree.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/subagents.test.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/layout-sidebar-view.test.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/command-palette/index.tsx`

_Importance: 5 · Confidence: 1_
