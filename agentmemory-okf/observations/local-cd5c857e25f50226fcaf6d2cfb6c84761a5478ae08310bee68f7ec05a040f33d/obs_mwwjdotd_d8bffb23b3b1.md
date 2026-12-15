---
type: CommandRun
title: Git cherry-pick continuation failed due to ESLint error
description: Attempting to continue cherry-pick on branch merge_project
resource: agentmemory://observation/obs_mwwjdotd_d8bffb23b3b1
tags: ["git cherry-pick", "lefthook", "eslint configuration", "node dependency error", "ERR_MODULE_NOT_FOUND", "commandrun"]
timestamp: 2026-11-25T19:48:33.889937+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 6
confidence: 1
---
# Summary

The attempt to continue a git cherry-pick failed because the pre-commit hook (lefthook) triggered an ESLint run that crashed. The crash was caused by a missing dependency 'globals' required by the ESLint configuration file.

## Facts
- Currently cherry-picking commit a29d762921
- Files staged: apps/desktop/src/app/chat/sidebar/index.tsx, apps/desktop/src/app/chat/sidebar/projects/workspace-groups.ts, apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx, apps/desktop/src/types/hermes.ts
- Lefthook pre-commit hook failed during 'lint desktop app' task
- Error: [ERR_MODULE_NOT_FOUND]: Cannot find package 'globals' imported from apps/desktop/eslint.config.mjs

## Concepts
- git cherry-pick
- lefthook
- eslint configuration
- node dependency error
- ERR_MODULE_NOT_FOUND

## Files
- `apps/desktop/eslint.config.mjs`
- `apps/desktop/src/app/chat/sidebar/index.tsx`
- `apps/desktop/src/app/chat/sidebar/projects/workspace-groups.ts`
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `apps/desktop/src/types/hermes.ts`

_Importance: 6 · Confidence: 1_
