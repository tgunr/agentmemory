---
type: CommandRun
title: Desktop app TSC, ESLint, and i18n checks completed
description: Ran in ~/.hermes/hermes-agent/apps/desktop with exit code 0
resource: agentmemory://observation/obs_muo8doaa_3011dabeb474
tags: ["ESLint", "TypeScript type checking", "i18n key validation", "react-hooks/exhaustive-deps", "perfectionist/sort-named-imports", "padding-line-between-statements", "commandrun"]
timestamp: 2026-09-30T14:59:03.342245+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 4
confidence: 1
---
# Summary

Ran TypeScript type checking, ESLint on six source/test files, and an i18n key consistency check on the desktop app. TypeScript passed cleanly. ESLint found one import-sorting error and two warnings (one fixable import order, one blank-line spacing, one unnecessary useMemo dependency). The i18n verification passed. All issues are minor and lint-fixable.

## Facts
- tsc --noEmit produced no output (type check passed)
- ESLint reported 3 problems: 1 error and 2 warnings across two files
- Error: session-context-rail.dom.test.tsx line 8:24 — perfectionist/sort-named-imports expects "$projectScope" before "ALL_PROJECTS"
- Warning: session-context-rail.dom.test.tsx line 59:3 — padding-line-between-statements expects blank line before statement
- Warning: use-statusbar-items.tsx line 280:68 — react-hooks/exhaustive-deps: unnecessary dependency 'projectTree' in useMemo
- 1 error and 1 warning are potentially fixable with eslint --fix
- i18n key check verified locales/_keys.desktop.json successfully

## Concepts
- ESLint
- TypeScript type checking
- i18n key validation
- react-hooks/exhaustive-deps
- perfectionist/sort-named-imports
- padding-line-between-statements

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `~/.hermes/hermes-agent/apps/desktop/src/app/shell/session-context-rail.dom.test.tsx`
- `~/.hermes/hermes-agent/apps/desktop/src/app/shell/session-context-rail.tsx`
- `~/.hermes/hermes-agent/apps/desktop/src/app/shell/session-context-rail.test.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/i18n/types.ts`
- `~/.hermes/hermes-agent/locales/_keys.desktop.json`

_Importance: 4 · Confidence: 1_
