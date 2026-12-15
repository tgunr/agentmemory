---
type: CommandRun
title: Run TypeScript type check and ESLint
description: Checking apps/desktop for type errors and linting issues
resource: agentmemory://observation/obs_mwwjga7h_9cc0858ee566
tags: ["TypeScript type checking", "ESLint", "React hooks exhaustive-deps", "import sorting", "commandrun"]
timestamp: 2026-11-25T19:50:34.925125+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 4
confidence: 1
---
# Summary

The agent ran type checking and linting on the desktop application. The results revealed several linting violations regarding import sorting, control flow braces, and React hook dependency arrays that need addressing.

## Facts
- Command executed: pnpm exec tsc --noEmit and pnpm exec eslint on specific files
- Found 4 errors and 16 warnings total
- ESLint errors include 'perfectionist/sort-imports' and 'curly' (missing braces after if)
- React hook warnings: 'react-hooks/exhaustive-deps' in useMemo (unnecessary and missing dependencies)

## Concepts
- TypeScript type checking
- ESLint
- React hooks exhaustive-deps
- import sorting

## Files
- `apps/desktop/src/app/chat/sidebar/index.tsx`
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `apps/desktop/src/app/chat/sidebar/projects/workspace-groups.ts`
- `src/types/hermes.ts`

_Importance: 4 · Confidence: 1_
