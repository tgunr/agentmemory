---
type: CommandRun
title: ESLint --fix reports unused useMemo dependency
description: Ran eslint on shell session-context and statusbar hooks
resource: agentmemory://observation/obs_muo81azh_9b8c349af5fa
tags: ["React Hooks exhaustive-deps", "ESLint linting", "useMemo dependency array", "commandrun"]
timestamp: 2026-09-30T14:49:26.234457+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 4
confidence: 1
---
# Summary

ESLint was run with --fix on two shell hook files. It found one warning about an unnecessary 'projectTree' dependency in a useMemo call in use-statusbar-items.tsx, but no errors. The --fix flag did not auto-resolve the warning.

## Facts
- Command: eslint --fix src/app/shell/session-context-rail.tsx src/app/shell/hooks/use-statusbar-items.tsx
- Working directory: ~/.hermes/hermes-agent/apps/desktop
- 1 warning found in use-statusbar-items.tsx line 280 column 68
- Warning: React Hook useMemo has unnecessary dependency 'projectTree' (react-hooks/exhaustive-deps)
- 0 errors, 1 warning; exit code 0

## Concepts
- React Hooks exhaustive-deps
- ESLint linting
- useMemo dependency array

## Files
- `src/app/shell/session-context-rail.tsx`
- `src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 4 · Confidence: 1_
