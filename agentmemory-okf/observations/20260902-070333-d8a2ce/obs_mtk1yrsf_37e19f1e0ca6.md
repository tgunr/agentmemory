---
type: CommandRun
title: Git branch creation failure
description: Attempting to checkpoint workspace changes on a new local branch
resource: agentmemory://observation/obs_mtk1yrsf_37e19f1e0ca6
tags: ["git branch collision", "git ref namespace", "git checkout", "commandrun"]
timestamp: 2026-09-02T12:08:43.307947+00:00
source: agentmemory
session_id: 20260902_070333_d8a2ce
importance: 4
confidence: 1
---
# Summary

The agent tried to checkpoint multiple file changes by creating a new branch with a 'local/' prefix. This failed because a branch named 'local' already exists in the repository, causing a naming collision in the Git ref namespace.

## Facts
- Command attempted to create a branch named local/changes-[timestamp]
- Git error: fatal: 'refs/heads/local' exists; cannot create 'refs/heads/local/changes-...'
- The error occurs because a branch named 'local' already exists, preventing the creation of a nested 'local/' namespace

## Concepts
- git branch collision
- git ref namespace
- git checkout

## Files
- `apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`
- `apps/desktop/src/app/chat/sidebar/index.tsx`
- `apps/desktop/src/app/chat/sidebar/profile-switcher.tsx`
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `tui_gateway/methods_tools.py`

_Importance: 4 · Confidence: 1_
