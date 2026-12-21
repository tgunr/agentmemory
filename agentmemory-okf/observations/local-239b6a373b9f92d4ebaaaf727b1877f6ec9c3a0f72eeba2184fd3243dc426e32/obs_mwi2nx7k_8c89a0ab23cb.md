---
type: CommandRun
title: Inspect commit cc8ac42591 statusbar project picker
description: git show on use-statusbar-items.tsx for the Projects archive/statusbar feature
resource: agentmemory://observation/obs_mwi2nx7k_8c89a0ab23cb
tags: ["project archiving", "reversible delete with undo toast", "statusbar project picker", "project scope state", "active project pointer", "proyectos archivados", "React useMemo selector", "git show commit inspection", "commandrun"]
timestamp: 2026-11-15T16:51:51.386847+00:00
source: agentmemory
session_id: local-239b6a373b9f92d4ebaaaf727b1877f6ec9c3a0f72eeba2184fd3243dc426e32
importance: 6
confidence: 1
---
# Summary

Ran git show on commit cc8ac42591 limited to apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx. The commit adds a statusbar Projects picker that mirrors the sidebar tree and implements reversible archiving of projects, including clearing the active pointer atomically when the active project is archived. Output was truncated, so the full menuItems list and any remaining diff hunks were not seen.

## Facts
- Commit cc8ac42591cd068dcf9b97acdca39e6b6e8e0c69 by Dave Carlton (Sun Nov 1 04:35:45 2026 -0600): "feat(desktop): archive Projects from the sidebar and switch them from the statusbar"
- Archive is delete's reversible sibling: folders, chats, and any kanban binding survive so the toast Undo restores the row exactly; the menu hides archive for auto rows that have no stored record to flag.
- Archiving the ACTIVE project clears the active pointer in the same transaction in hermes_cli/projects_db.py, because the sidebar hides archived rows and a dangling pointer would leave no visible active project while the backend still judges new sessions against it.
- Restore is deliberately not symmetric: the project comes back inactive and re-activation stays explicit.
- Statusbar gains the sidebar tree's door: its label is the project currently in view; sidebar scope ($projectScope) wins over the durable active pointer ($activeProjectId), both being ids into the same tree the sidebar renders.
- Menu enters any project or returns to All projects.
- Import change: removed `$projectTree, projectNameForCwd` from '@/store/projects' and added `$projectScope, ALL_PROJECTS, exitProjectScope` from '@/store/project-scope' plus `$activeProjectId, $projectTree, enterProject, projectNameForCwd` from '@/store/projects'.
- New logic in useStatusbarItems: `currentProjectId = projectScope === ALL_PROJECTS ? activeProjectId : projectScope`; `currentProject` memoized via `projectTree.find(p => p.id === currentProjectId)`.
- New menu item id 'projects', icon Codicon "root-folder" size 0.75rem, label `currentProject?.label ?? copy.projects`, menuClassName 'w-64', hidden when `!sessionsShowing || projectTree.length === 0`.
- menuItems starts with a 'projects-all' entry (icon "list-unordered") only when projectScope !== ALL_PROJECTS, calling exitProjectScope; label copy.allProjects.

## Concepts
- project archiving
- reversible delete with undo toast
- statusbar project picker
- project scope state
- active project pointer
- proyectos archivados
- React useMemo selector
- git show commit inspection

## Files
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `hermes_cli/projects_db.py`
- `apps/desktop/src/store/projects`
- `apps/desktop/src/store/project-scope`

_Importance: 6 · Confidence: 1_
