---
type: CommandRun
title: Codebase exploration via terminal
description: Inspecting UI components and project tree state management
resource: agentmemory://observation/obs_mwwl8kte_e9eb0ad79b48
tags: ["MenuKit pattern", "Dropdown vs Context Menu abstraction", "state management atom", "$projectTree", "computed properties", "commandrun"]
timestamp: 2026-11-25T20:40:34.658440+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 4
confidence: 1
---
# Summary

The user executed a compound command to inspect the MenuKit pattern in the UI components and locate the definition and usage of the $projectTree state atom. This helps understand how project hierarchy is shared across the desktop application.

## Facts
- components/ui/actions-menu.tsx defines a MenuKit interface to unify Dropdown and Context menu components.
- DROPDOWN_KIT and CONTEXT_KIT provide standardized implementations of MenuKit.
- $projectTree is an atom of type SidebarProjectTree[] located in store/project-tree.ts.
- $projectTree is exported from './project-tree' and used in computed properties like $projectOwnerBySessionId.

## Concepts
- MenuKit pattern
- Dropdown vs Context Menu abstraction
- state management atom
- $projectTree
- computed properties

## Files
- `apps/desktop/src/components/ui/actions-menu.tsx`
- `apps/desktop/src/store/projects.ts`
- `apps/desktop/src/store/project-tree.ts`

_Importance: 4 · Confidence: 1_
