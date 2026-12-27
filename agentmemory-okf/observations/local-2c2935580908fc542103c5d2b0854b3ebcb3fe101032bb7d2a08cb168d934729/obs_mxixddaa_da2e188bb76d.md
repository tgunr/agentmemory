---
type: CommandRun
title: Grep project scope usage in status bar hook
description: Inspected apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx
resource: agentmemory://observation/obs_mxixddaa_da2e188bb76d
tags: ["project scope state", "status bar hooks", "React useMemo", "commandrun"]
timestamp: 2026-12-11T11:51:09.442787+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 4
confidence: 1
---
# Summary

The grep located how the status bar hook reads project state and enters a project. It confirms project tree, active project, and project scope are consumed there, with project selection wired through enterProject.

## Facts
- Line 63 imports $projectScope, ALL_PROJECTS, and exitProjectScope from @/store/project-scope
- Line 64 imports $activeProjectId, $projectTree, enterProject, and projectNameForCwd from @/store/projects
- Line 405 calls useStore($projectTree)
- Line 406 computes projectName with useMemo(projectNameForCwd(currentCwd), [currentCwd, projectTree])
- Line 412 calls useStore($activeProjectId)
- Line 413 calls useStore($projectScope)
- Line 766 invokes enterProject(project.id) in an onSelect handler

## Concepts
- project scope state
- status bar hooks
- React useMemo

## Files
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 4 · Confidence: 1_
