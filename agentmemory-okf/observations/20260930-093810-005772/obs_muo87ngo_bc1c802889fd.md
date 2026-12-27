---
type: CommandRun
title: ESLint check on use-statusbar-items.tsx in clean tree
description: Stashed local changes to lint baseline file; warning found
resource: agentmemory://observation/obs_muo87ngo_bc1c802889fd
tags: ["React Hooks exhaustive-deps", "useMemo dependency array", "eslint lint baseline", "commandrun"]
timestamp: 2026-09-30T14:54:22.341674+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 3
confidence: 1
---
# Summary

Ran eslint against the baseline (stashed) version of use-statusbar-items.tsx to isolate a pre-existing lint warning. The only issue reported is an unnecessary 'projectTree' dependency in a useMemo at line 285. Stash was restored afterward, leaving the working tree changes intact including new session-context-rail files.

## Facts
- File linted: apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx
- Result: 1 problem, 0 errors, 1 warning
- Warning at line 285:68: React Hook useMemo has unnecessary dependency 'projectTree' (react-hooks/exhaustive-deps)
- Working tree restored via git stash pop; modified files: use-statusbar-items.tsx, i18n/en.ts, i18n/types.ts, locales/_keys.desktop.json
- New untracked files: apps/desktop/src/app/shell/session-context-rail.test.ts, apps/desktop/src/app/shell/session-context-rail.tsx

## Concepts
- React Hooks exhaustive-deps
- useMemo dependency array
- eslint lint baseline

## Files
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `apps/desktop/src/i18n/en.ts`
- `apps/desktop/src/i18n/types.ts`
- `locales/_keys.desktop.json`
- `apps/desktop/src/app/shell/session-context-rail.test.ts`
- `apps/desktop/src/app/shell/session-context-rail.tsx`

_Importance: 3 · Confidence: 1_
