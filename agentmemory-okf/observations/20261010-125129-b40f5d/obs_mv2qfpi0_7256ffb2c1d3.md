---
type: CommandRun
title: Git status shows session-context-rail feature in progress
description: Working tree at ~/.hermes/hermes-agent with staged and untracked session-context files
resource: agentmemory://observation/obs_mv2qfpi0_7256ffb2c1d3
tags: ["git status", "git stash", "session-context-rail feature", "TypeScript React component", "commandrun"]
timestamp: 2026-10-10T18:33:17.779190+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 5
confidence: 1
---
# Summary

Inspected the git state of the hermes-agent repository. The working tree contains an in-progress session-context feature with staged store files, i18n updates, and hook changes, plus untracked session-context-rail component and tests. Stash@{0} holds a larger WIP session-context-rail changeset intended before a tg/main merge, spanning 11 files including shared gateway contracts and TUI gateway Python code.

## Facts
- Command: git status --short; git stash list; git stash show --stat stash@{0}; git diff --cached --stat; git diff --stat
- Staged modifications: apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx, apps/desktop/src/i18n/en.ts, apps/desktop/src/i18n/types.ts
- Staged additions: apps/desktop/src/store/session-context.ts (144 insertions), apps/desktop/src/store/session-context.test.ts (205 insertions)
- Untracked files: apps/desktop/src/app/shell/session-context-rail.tsx, session-context-rail.test.ts, session-context-rail.dom.test.tsx
- Stash@{0}: "WIP session-context-rail before tg/main merge" — 11 files changed, 517 insertions, 23 deletions
- Staged diff stat: 5 files changed, 406 insertions(+), 26 deletions(-)
- Stash@{0} includes shared gateway contract, locales, tui_gateway Python files, and hermes_cli/venv_sync.py

## Concepts
- git status
- git stash
- session-context-rail feature
- TypeScript React component

## Files
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `apps/desktop/src/i18n/en.ts`
- `apps/desktop/src/i18n/types.ts`
- `apps/desktop/src/store/session-context.ts`
- `apps/desktop/src/store/session-context.test.ts`
- `apps/desktop/src/app/shell/session-context-rail.tsx`
- `apps/desktop/src/app/shell/session-context-rail.test.ts`
- `apps/desktop/src/app/shell/session-context-rail.dom.test.tsx`

_Importance: 5 · Confidence: 1_
