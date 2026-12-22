---
type: CommandRun
title: Git history inspection for project-menu.tsx
description: Ran git status and git log in hermes-agent repository
resource: agentmemory://observation/obs_mxm40nxh_b87592bffcb7
tags: ["git history", "desktop sidebar project menu", "commandrun"]
timestamp: 2026-12-13T17:20:32.549901+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 3
confidence: 1
---
# Summary

Inspected git status and recent commit history for project-menu.tsx in the hermes-agent desktop app. The working tree is clean, and three recent commits show the file was modified to archive sidebar projects, add a Clear active option, and remove a dead Reveal in Webapp menu item. Main branch is at commit 2b1fbf29928.

## Facts
- Repository path: /Users/davec/.hermes/hermes-agent
- Working tree is clean (git status --short produced no output)
- File inspected: apps/desktop/src/app/chat/sidebar/projects/project-menu.tsx
- Commit a5ac232c70: feat(desktop): archive Projects from the sidebar and switch them from the statusbar
- Commit d158def33f: fix(desktop): the active project's menu offers Clear active
- Commit a11b1ae2cc: fix(desktop): sidebar project menus drop a dead Reveal in the Webapp
- Main branch head: 2b1fbf29928fdbedb65f01539f18bbdb6f1399ad chore: land stashed lint and desktop i18n index fixes

## Concepts
- git history
- desktop sidebar project menu

## Files
- `apps/desktop/src/app/chat/sidebar/projects/project-menu.tsx`

_Importance: 3 · Confidence: 1_
