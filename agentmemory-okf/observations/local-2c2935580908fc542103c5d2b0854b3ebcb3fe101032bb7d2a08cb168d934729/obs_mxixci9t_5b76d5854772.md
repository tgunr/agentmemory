---
type: CommandRun
title: Reviewed commit 799482227f changes to statusbar project selector
description: git show diff for apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx
resource: agentmemory://observation/obs_mxixci9t_5b76d5854772
tags: ["Git diff review", "React hook statusbar items", "Project scope state", "Sidebar project tree sync", "Zustand store selectors", "commandrun"]
timestamp: 2026-12-11T11:50:29.249601+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

Inspected a git diff adding a project selector to the desktop statusbar that mirrors the sidebar's project tree and scope. The change ties the statusbar label and menu to the active project so both surfaces agree on the current project, hiding the item when no project exists. Useful for understanding how project scope and statusbar items are wired together in the Hermes desktop app.

## Facts
- Command ran: cd ~/.hermes/hermes-agent && git show 799482227f -- apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx | sed -n '20,140p'
- Diff imports $projectScope, ALL_PROJECTS, exitProjectScope from '@/store/project-scope' and $activeProjectId, $projectTree, enterProject, projectNameForCwd from '@/store/projects'
- Added logic: currentProjectId = projectScope === ALL_PROJECTS ? activeProjectId : projectScope, then currentProject via useMemo finding project with matching id in projectTree
- New statusbar item id 'projects' uses Codicon root-folder, label currentProject?.label ?? copy.projects, menuClassName 'w-64', hidden until sessionsShowing and projectTree.length > 0
- Menu includes optional 'projects-all' row calling exitProjectScope() when projectScope is not ALL_PROJECTS, plus per-project items with check icon for current, home icon for isNoProject, otherwise root-folder; selection enters project via enterProject
- Intended behavior: sidebar view scope wins for "where am I", falling back to durable activeProjectId, keeping statusbar and tree consistent

## Concepts
- Git diff review
- React hook statusbar items
- Project scope state
- Sidebar project tree sync
- Zustand store selectors

## Files
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 5 · Confidence: 1_
