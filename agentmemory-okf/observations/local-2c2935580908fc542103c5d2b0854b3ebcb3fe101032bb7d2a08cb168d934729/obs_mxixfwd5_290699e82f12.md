---
type: file_edit
title: Resolve merge conflict in use-statusbar-items.tsx
description: Removed projectNameForCwd import while keeping project scope imports
resource: agentmemory://observation/obs_mxixfwd5_290699e82f12
tags: ["merge conflict resolution", "import cleanup", "file_edit"]
timestamp: 2026-12-11T11:53:07.481748+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A merge conflict in use-statusbar-items.tsx was resolved by keeping both the project-scope and projects store imports but removing projectNameForCwd, which was only present in the feature branch. This reconciles the HEAD side (which lacked the feature's additions) with the feature branch.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx
- Merge conflict between HEAD and feat(desktop): archive Projects from sidebar branch
- Resolved imports to: $projectScope, ALL_PROJECTS, exitProjectScope from '@/store/project-scope' and $activeProjectId, $projectTree, enterProject from '@/store/projects'
- Dropped projectNameForCwd from the projects import
- Patch applied successfully

## Concepts
- merge conflict resolution
- import cleanup

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 5 · Confidence: 1_
