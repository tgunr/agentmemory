---
type: Search
title: Inspected SidebarProjectTree interface and ConnectionState types
description: Type inspection in hermes-agent desktop app
resource: agentmemory://observation/obs_muo3c2uo_3c6be18af932
tags: ["SidebarProjectTree type", "workspace tree data model", "isAuto git repo promotion", "no-project synthetic bucket", "ConnectionState gateway atom", "@hermes/shared types", "search"]
timestamp: 2026-09-30T12:37:50.827140+00:00
source: agentmemory
session_id: 20260930_072826_2d5a05
importance: 3
confidence: 1
---
# Summary

Investigated the SidebarProjectTree type to understand sidebar project/workspace grouping, confirming it distinguishes auto-promoted git repos (isAuto) from the synthetic "Home" bucket (isNoProject). Also verified ConnectionState comes from the shared package and is exposed via the $gatewayState atom with a setGatewayState updater in session store.

## Facts
- SidebarProjectTree is exported as an interface at line 54 of src/app/chat/sidebar/projects/workspace-groups.ts
- SidebarProjectTree fields: id: string, label: string, path: null | string, color?: null | string, icon?: null | string, archived?: boolean, isAuto?: boolean, isNoProject?: boolean, repos: SidebarWorkspaceTree[], sessionCount: number
- isAuto marks a git repo root auto-promoted (not a user-created projects.db row); deletable = dismissable
- isNoProject marks the synthetic bucket labeled "Home" holding unclaimed sessions; it has no folder or repo/worktree structure, only one lane for rows
- src/store/session.ts imports ConnectionState from '@hermes/shared' (line 1)
- session.ts defines $gatewayState = atom<ConnectionState>('idle') at line 952 and setGatewayState = (next: Updater<ConnectionState>) => updateAtom($gatewayState, next) at line 1483
- Working directory: ~/.hermes/hermes-agent/apps/desktop

## Concepts
- SidebarProjectTree type
- workspace tree data model
- isAuto git repo promotion
- no-project synthetic bucket
- ConnectionState gateway atom
- @hermes/shared types

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/workspace-groups.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/store/session.ts`

_Importance: 3 · Confidence: 1_
