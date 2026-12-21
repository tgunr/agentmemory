---
type: CommandRun
title: Checked git status and stash list in hermes-agent repo
description: Run in /Users/davec/.hermes/hermes-agent; showed modified, untracked, and stashed changes
resource: agentmemory://observation/obs_munyvcpb_096cf4553423
tags: ["git status", "git stash", "working tree changes", "untracked files", "commandrun"]
timestamp: 2026-09-30T10:32:51.980618+00:00
source: agentmemory
session_id: 20260930_053127_999441
importance: 2
confidence: 1
---
# Summary

A terminal command inspected the working tree and stash history of the hermes-agent repository. It revealed several in-progress edits and an untracked sidebar switcher component, plus a rich stash history, indicating active development with uncommitted work. This context matters before any commits, branches, or further modifications.

## Facts
- Modified tracked files: apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx, apps/desktop/src/i18n/en.ts, apps/desktop/src/i18n/types.ts, and package.json
- Untracked file: apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx
- Five stash entries exist, including stash@{0} "On main: hermes-update-autostash-20260927-163524" and stash@{1} "WIP on main: 251e5f7c0a refactor(tui_gateway): one lease-metadata constructor, takeover selector/effector split, mark clears on re-own"
- Command exited with code 0

## Concepts
- git status
- git stash
- working tree changes
- untracked files

## Files
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `apps/desktop/src/i18n/en.ts`
- `apps/desktop/src/i18n/types.ts`
- `package.json`
- `apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx`

_Importance: 2 · Confidence: 1_
