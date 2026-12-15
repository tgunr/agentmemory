---
type: file_edit
title: Implement nested project hierarchy in sidebar
description: Refactor project sorting to support depth-first nesting
resource: agentmemory://observation/obs_mwwl7e8s_b709562aa1bd
tags: ["depth-first traversal", "hierarchical data structures", "TypeScript interfaces", "nested projects", "file_edit"]
timestamp: 2026-11-25T20:39:39.484389+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 7
confidence: 1
---
# Summary

The project sidebar was refactored to support a hierarchical view. By implementing a depth-first traversal (`nestProjects`), children now follow their parents in the list, even after manual drag-and-drop reordering.

## Facts
- Created `nestProjects` helper in `app/chat/sidebar/projects/model.ts` to convert a flat list into a depth-first ordered list with depth metadata.
- Added `projectSubtreeIds` to retrieve all descendant IDs of a given project.
- Updated `app/chat/sidebar/index.tsx` to use `nestProjects` after initial sorting to ensure child projects appear immediately below their parents in the UI.
- The nesting logic is designed to be resilient to "parent cycles" or missing parents by treating them as top-level branches.

## Concepts
- depth-first traversal
- hierarchical data structures
- TypeScript interfaces
- nested projects

## Files
- `apps/desktop/src/app/chat/sidebar/projects/model.ts`
- `apps/desktop/src/app/chat/sidebar/index.tsx`

_Importance: 7 · Confidence: 1_
