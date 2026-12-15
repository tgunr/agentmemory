---
type: CommandRun
title: Git cherry-pick commit
description: Committing changes to merge_project branch
resource: agentmemory://observation/obs_mwwjme7r_504ff8b1c368
tags: ["git cherry-pick", "depth-first hierarchy", "status bar UI", "git commit", "commandrun"]
timestamp: 2026-11-25T19:55:20.055552+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 5
confidence: 1
---
# Summary

The user performed a cherry-pick operation to bring project hierarchy changes into the merge_project branch. This includes updates to the statusbar menu depth-first listing and fixing lint/prettier issues.

## Facts
- Commit message details parent/child hierarchy for statusbar menu and hierarchy helper positioning.
- Files modified: apps/desktop/src/app/chat/sidebar/index.tsx, .../app/chat/sidebar/projects/workspace-groups.ts, .../src/app/shell/hooks/use-statusbar-items.tsx, and apps/desktop/src/types/hermes.ts.
- A minor git error occurred: 'option `reset-author' takes no value', but the command execution continued.
- New commit hash: 71b7aeb3a5

## Concepts
- git cherry-pick
- depth-first hierarchy
- status bar UI
- git commit

## Files
- `apps/desktop/src/app/chat/sidebar/index.tsx`
- `apps/desktop/src/app/chat/sidebar/projects/workspace-groups.ts`
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `apps/desktop/src/types/hermes.ts`

_Importance: 5 · Confidence: 1_
