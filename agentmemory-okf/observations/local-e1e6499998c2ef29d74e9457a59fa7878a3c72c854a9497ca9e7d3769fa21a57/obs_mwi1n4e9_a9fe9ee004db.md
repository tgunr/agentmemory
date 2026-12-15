---
type: discovery
title: Analyze Project Switching Implementation in Statusbar
description: Git history and code inspection of use-statusbar-items.tsx
resource: agentmemory://observation/obs_mwi1n4e9_a9fe9ee004db
tags: ["project scope", "status bar implementation", "project tree", "cwd fallback", "state management", "discovery"]
timestamp: 2026-11-15T16:23:14.360093+00:00
source: agentmemory
session_id: local-e1e6499998c2ef29d74e9457a59fa7878a3c72c854a9497ca9e7d3769fa21a57
importance: 6
confidence: 1
---
# Summary

The user investigated the recent architectural shift of moving project management from the sidebar to the statusbar. By examining git history and the use-statusbar-items.tsx hook, the current logic for deriving the active project and handling project scope was identified.

## Facts
- Current branch is main.
- Recent commit cc8ac42591 moved Projects from the sidebar to the statusbar.
- The statusbar uses $projectScope and $activeProjectId from @/store/projects and @/store/project-scope.
- Project identification logic prioritizes $projectScope (sidebar view) over the active project ID.
- The statusbar label falls back to the current working directory (CWD) leaf if no named project is found.

## Concepts
- project scope
- status bar implementation
- project tree
- cwd fallback
- state management

## Files
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 6 · Confidence: 1_
