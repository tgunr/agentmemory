---
type: CommandRun
title: Run Prettier and ESLint checks
description: Verification of code style and linting rules in desktop app
resource: agentmemory://observation/obs_mwwllfdp_148ccdb66e8d
tags: ["Prettier", "ESLint", "react-hooks/exhaustive-deps", "padding-line-between-statements", "commandrun"]
timestamp: 2026-11-25T20:50:34.141785+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 4
confidence: 1
---
# Summary

Executed a compound command to check formatting and linting for modified TypeScript files. The check identified style issues in test files and dependency array warnings in a React hook.

## Facts
- Prettier found code style issues in src/app/chat/sidebar/projects/model.test.ts and project-menu.test.tsx.
- ESLint reported a padding-line-between-statements warning in model.test.ts.
- ESLint reported two react-hooks/exhaustive-deps warnings in use-statusbar-items.tsx regarding useMemo dependencies.

## Concepts
- Prettier
- ESLint
- react-hooks/exhaustive-deps
- padding-line-between-statements

## Files
- `apps/desktop/src/app/chat/sidebar/projects/model.test.ts`
- `apps/desktop/src/app/chat/sidebar/projects/project-menu.test.tsx`
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 4 · Confidence: 1_
