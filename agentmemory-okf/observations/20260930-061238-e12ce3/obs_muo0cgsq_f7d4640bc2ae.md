---
type: CommandRun
title: Run ESLint on specific files
description: Checking for linting errors and warnings in desktop app source
resource: agentmemory://observation/obs_muo0cgsq_f7d4640bc2ae
tags: ["ESLint", "React hooks", "useMemo", "exhaustive-deps", "commandrun"]
timestamp: 2026-09-30T11:14:10.056391+00:00
source: agentmemory
session_id: 20260930_061238_e12ce3
importance: 3
confidence: 1
---
# Summary

The linting command was executed on several files to ensure code quality. A warning was discovered regarding an unnecessary dependency in a useMemo hook, which should be addressed to follow React best practices.

## Facts
- ESLint identified 1 warning in src/app/shell/hooks/use-statusbar-items.tsx
- Warning: React Hook useMemo has an unnecessary dependency: 'projectTree' (react-hooks/exhaustive-deps)
- Exit code: 0

## Concepts
- ESLint
- React hooks
- useMemo
- exhaustive-deps

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/types.ts`

_Importance: 3 · Confidence: 1_
