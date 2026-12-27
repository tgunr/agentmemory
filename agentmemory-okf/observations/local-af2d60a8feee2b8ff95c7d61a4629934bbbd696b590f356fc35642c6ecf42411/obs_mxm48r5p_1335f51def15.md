---
type: CommandRun
title: Git diff reveals archive feature for sidebar project menu
description: Terminal command `git show 05254116f9` on project-menu.tsx
resource: agentmemory://observation/obs_mxm48r5p_1335f51def15
tags: ["git diff", "archive project", "optimistic UI with undo toast", "sidebar project menu", "active pointer transaction", "commandrun"]
timestamp: 2026-12-13T17:26:49.981864+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 5
confidence: 1
---
# Summary

A terminal command displayed a git commit diff showing the addition of an archive feature to the desktop sidebar project menu. The feature lets users hide project rows reversibly, with undo via toast notification, and automatically clears the active pointer when archiving the current project. This matters because it changes project lifecycle behavior in the UI and coordinates with the backend database layer.

## Facts
- Commit 05254116f9e55bcd2ad2bb393ab33a26e2ef8e0c titled "feat(desktop): archive Projects from the sidebar and switch them from the statusbar"
- Modified file: apps/desktop/src/app/chat/sidebar/projects/project-menu.tsx
- Added `archiveProject` import and `archive()` function that calls `archiveProject(id)` optimistically
- Archive hides the project row but preserves folders, chats, and kanban bindings; toast Undo calls `archiveProject(id, true)` to restore
- Archive applies only to explicit projects, not auto rows (no stored record to flag)
- Archiving the active project clears the active pointer in the same transaction via hermes_cli/projects_db.py
- Restore is asymmetric: project returns inactive and re-activation remains explicit
- ArchiveItem appears in the danger block without a confirm dialog, relying on the 8-second toast Undo

## Concepts
- git diff
- archive project
- optimistic UI with undo toast
- sidebar project menu
- active pointer transaction

## Files
- `apps/desktop/src/app/chat/sidebar/projects/project-menu.tsx`

_Importance: 5 · Confidence: 1_
