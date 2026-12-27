---
type: CommandRun
title: Git repository state inspection for hermes-agent
description: Ran git branch/status/log/remote/show-ref in /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_munwvjad_9762018a3e2b
tags: ["git branch", "git status", "git remote", "repository state", "commandrun"]
timestamp: 2026-09-30T09:37:01.283600+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 5
confidence: 0.9
---
# Summary

Inspected the git state of the hermes-agent repository to understand branch layout, pending changes, and remote tracking. The working tree on main has six modified files and one untracked file, and main is ahead 20650 and behind 1 relative to tg/main. Remotes are origin (NousResearch/hermes-agent) and tg (tgunr/hermes-agent).

## Facts
- Current branch is main, tracked against tg/main

## Concepts
- git branch
- git status
- git remote
- repository state

## Files
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `apps/desktop/src/i18n/en.ts`
- `apps/desktop/src/i18n/types.ts`
- `gateway/run.py`
- `hermes_cli/kanban_db_dispatch.py`
- `package.json`
- `apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx`

_Importance: 5 · Confidence: 0.9_
