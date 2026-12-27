---
type: Error
title: Git rebase conflict in zh.ts during Projects archive feature
description: Rebase of commit 05254116f9 "feat(desktop): archive Projects from the sidebar..." paused on merge conflict
resource: agentmemory://observation/obs_mxm3yr15_0addfa5bfedf
tags: ["git rebase conflict", "i18n merge conflict", "Projects archive feature", "error"]
timestamp: 2026-12-13T17:19:03.257838+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 5
confidence: 1
---
# Summary

A git rebase --continue hit a content conflict in the Chinese i18n file while applying the Projects archive/statusbar feature commit. Other affected files auto-merged cleanly. The rebase is paused pending manual resolution of apps/desktop/src/i18n/zh.ts.

## Facts
- Conflict (content) in apps/desktop/src/i18n/zh.ts
- Auto-merged: apps/desktop/src/i18n/zh_projects.ts, apps/desktop/src/store/projects.ts, hermes_cli/projects_db.py, tests/tui_gateway/test_projects_rpc.py
- Commit being applied: 05254116f9 feat(desktop): archive Projects from the sidebar and switch them from the statusbar
- Rebase halted; requires manual conflict resolution then git add and rebase --continue (or --skip/--abort)

## Concepts
- git rebase conflict
- i18n merge conflict
- Projects archive feature

## Files
- `apps/desktop/src/i18n/zh.ts`
- `apps/desktop/src/i18n/zh_projects.ts`
- `apps/desktop/src/store/projects.ts`
- `hermes_cli/projects_db.py`
- `tests/tui_gateway/test_projects_rpc.py`

_Importance: 5 · Confidence: 1_
