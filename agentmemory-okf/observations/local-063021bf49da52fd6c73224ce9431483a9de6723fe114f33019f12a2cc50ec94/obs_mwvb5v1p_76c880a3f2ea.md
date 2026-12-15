---
type: FileRead
title: Read projects store file
description: Inspecting the project state management implementation
resource: agentmemory://observation/obs_mwvb5v1p_76c880a3f2ea
tags: ["nanostores", "JSON-RPC", "state management", "atom", "fileread"]
timestamp: 2026-11-24T23:10:45.613688+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 3
confidence: 1
---
# Summary

The user is examining the `projects.ts` store to understand how project state, membership, and the project tree are managed. This file acts as a central hub for project-related atoms and re-exports tree logic from a sub-module.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts
- Uses `nanostores` for state management (atoms, computed).
- The `$projects` atom holds an array of `ProjectInfo`.
- Project state is served via live gateway JSON-RPC methods (`projects.*`).
- The `$projectTree` atom is re-exported from `./project-tree` to maintain compatibility.

## Concepts
- nanostores
- JSON-RPC
- state management
- atom

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`

_Importance: 3 · Confidence: 1_
