---
type: discovery
title: Locate sidebar profile filter implementation
description: Searching for persistent state usage in sidebar components
resource: agentmemory://observation/obs_mvwriu8a_4f4e8bb04e38
tags: ["persistent state management", "Jotai atoms", "persistentAtom", "React hooks", "discovery"]
timestamp: 2026-10-31T18:56:48.774508+00:00
source: agentmemory
session_id: local-3e140115fa5d0f8d79b0b0d66a75b1a9bb9f93977fb8d92d9edb1f39b3fb3435
importance: 5
confidence: 1
---
# Summary

The agent searched the codebase to understand how the sidebar profile filter is implemented and persisted. It identified that the filter state is managed via a persistent atom in the layout store and consumed by both the main sidebar index and the specific filter menu component.

## Facts
- $sidebarProfileFilter is defined as a persistentAtom in ./store/layout.ts:392
- app/chat/sidebar/filter-menu.tsx uses useStore($sidebarProfileFilter) on line 171
- app/chat/sidebar/index.tsx also references $sidebarProfileFilter on line 51
- The state management pattern involves jotai atoms (persistentAtom) and a useStore hook

## Concepts
- persistent state management
- Jotai atoms
- persistentAtom
- React hooks

## Files
- `./store/layout.ts`
- `app/chat/sidebar/filter-menu.tsx`
- `app/chat/sidebar/index.tsx`

_Importance: 5 · Confidence: 1_
