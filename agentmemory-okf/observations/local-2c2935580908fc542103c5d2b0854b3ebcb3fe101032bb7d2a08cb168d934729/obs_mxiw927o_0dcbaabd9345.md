---
type: CommandRun
title: Git diff reveals new "New project" menu item in statusbar items hook
description: Compared stash@{0}^ against stash@{0} for use-statusbar-items.tsx
resource: agentmemory://observation/obs_mxiw927o_0dcbaabd9345
tags: ["git diff", "statusbar items hook", "project creation menu", "React hooks dependencies", "use-statusbar-items.tsx", "commandrun"]
timestamp: 2026-12-11T11:19:48.852799+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A git diff was run against a stash to inspect pending changes to the statusbar items hook. The diff shows a "New project" option being added to the projects popup menu in the status bar, reusing the sidebar's new button label so both entry points to project creation stay in sync. The openProjectCreate action is imported and wired as the onSelect handler, with new dependencies added to keep the menu reactive to project scope and tree changes.

## Facts
- File modified: apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx
- Added import of openProjectCreate from '@/store/projects' alongside existing project imports
- Added newProjectLabel constant using t.sidebar.projects.newButton to reuse sidebar copy
- Added menu item id "projects-new" with add icon, newProjectLabel label, onSelect openProjectCreate(), and separatorBefore: true to the projects popup
- Added projectScope, projectTree, currentProjectId, and newProjectLabel to dependency array
- Command exit code 0, no errors, output captured via terminal tool

## Concepts
- git diff
- statusbar items hook
- project creation menu
- React hooks dependencies
- use-statusbar-items.tsx

## Files
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 5 · Confidence: 1_
