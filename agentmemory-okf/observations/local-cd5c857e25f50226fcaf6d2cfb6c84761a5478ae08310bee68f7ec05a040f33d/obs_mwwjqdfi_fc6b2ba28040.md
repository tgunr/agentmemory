---
type: file_edit
title: Refactor project hierarchy menu construction
description: Removing sorting logic from use-statusbar-items.tsx
resource: agentmemory://observation/obs_mwwjqdfi_fc6b2ba28040
tags: ["Depth-first search", "Tree traversal", "React hooks", "TypeScript", "file_edit"]
timestamp: 2026-11-25T19:58:25.662990+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 5
confidence: 1
---
# Summary

The user refactored the sidebar project tree logic to stop sorting nodes by label during the build process. This changes the tree traversal from a sorted alphabetical order to a standard tree order based on the input nodes.

## Facts
- Removed the `byLabel` sorting function from `buildProjectHierarchyMenuItems`.
- Removed the `.sort(byLabel)` call from the node iteration loop.
- Updated comment to reflect "Depth-first in tree order".
- The edit was applied to two paths: a git worktree and a cache scratch directory.

## Concepts
- Depth-first search
- Tree traversal
- React hooks
- TypeScript

## Files
- `/Users/davec/.hermes/.git/modules/hermes-agent/.worktrees/merge-project/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `/Users/davec/.hermes/cache/scratch/hier-verify/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 5 · Confidence: 1_
