---
type: CommandRun
title: Linting and Type Checking Validation
description: Running ESLint, Prettier, and TSC on recent changes
resource: agentmemory://observation/obs_mwwjlvsw_28fee4e5496c
tags: ["react-hooks/exhaustive-deps", "useMemo dependencies", "TypeScript type checking", "linting", "commandrun"]
timestamp: 2026-11-25T19:54:56.192675+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 5
confidence: 1
---
# Summary

The system executed a suite of validation tools including Prettier, ESLint, and TSC. While TypeScript passed, ESLint identified dependency array issues in useMemo hooks within the chat sidebar component.

## Facts
- ESLint reports 2 warnings in src/app/chat/sidebar/index.tsx related to react-hooks/exhaustive-deps
- Warning at 361:68: unnecessary dependency 'projectTree' in useMemo
- Warning at 770:5: missing dependencies 'currentProject?.label', 'currentProjectId', 'projectScope', and 'projectTree' in useMemo
- TypeScript compilation (tsc --noEmit) passed with exit code 0
- Modified files: src/app/chat/sidebar/index.tsx, src/app/chat/sidebar/projects/workspace-groups.ts, src/app/shell/hooks/use-statusbar-items.tsx, src/types/hermes.ts

## Concepts
- react-hooks/exhaustive-deps
- useMemo dependencies
- TypeScript type checking
- linting

## Files
- `src/app/chat/sidebar/index.tsx`
- `src/app/chat/sidebar/projects/workspace-groups.ts`
- `src/app/shell/hooks/use-statusbar-items.tsx`
- `src/types/hermes.ts`

_Importance: 5 · Confidence: 1_
