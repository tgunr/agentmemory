---
type: CommandRun
title: Git history shows desktop project switcher feature commit
description: hermes-agent repo, branch main ahead 21860/behind 1 vs tg/main
resource: agentmemory://observation/obs_muo0i5lf_e5ffff163836
tags: ["git status", "git log", "project switcher", "status bar", "desktop feature", "i18n", "commandrun"]
timestamp: 2026-09-30T11:18:35.473188+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

A terminal command inspected git state in ~/.hermes/hermes-agent, showing the main branch is far ahead of tg/main with one dirty file (package.json). The latest commit 1885b3b5b1 introduces a desktop project switcher in the status bar, including a new React component, status-bar item hooks, and English i18n entries.

## Facts
- Branch main is ahead 21860 commits and behind 1 relative to tg/main
- package.json has an uncommitted modification
- Commit 1885b3b5b1 by Dave Carlton: feat(desktop): add project switcher to the status bar
- Commit adds project-dropdown-switcher.tsx (154 lines) plus hooks, i18n, and locale files
- Feature adds a third scope selector beside gateway and profile switchers, listing active profile projects from $projectTree

## Concepts
- git status
- git log
- project switcher
- status bar
- desktop feature
- i18n

## Files
- `~/.hermes/hermes-agent/package.json`
- `apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx`
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `apps/desktop/src/i18n/en.ts`
- `apps/desktop/src/i18n/types.ts`
- `locales/_keys.desktop.json`

_Importance: 5 · Confidence: 1_
