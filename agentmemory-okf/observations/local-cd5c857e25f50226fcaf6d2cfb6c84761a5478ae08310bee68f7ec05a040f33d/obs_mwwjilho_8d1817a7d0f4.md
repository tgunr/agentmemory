---
type: CommandRun
title: Run ESLint and TSC on Desktop App Files
description: Attempting to lint and type-check specific files in apps/desktop
resource: agentmemory://observation/obs_mwwjilho_8d1817a7d0f4
tags: ["eslint --fix", "react-hooks/exhaustive-deps", "no-restricted-globals", "tsc --noEmit", "TypeScript", "commandrun"]
timestamp: 2026-11-25T19:52:22.860239+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 5
confidence: 1
---
# Summary

The agent attempted to run a multi-stage linting and type-checking command on specific desktop application files. The command failed to locate the 'apps/desktop' directory, but subsequent linting reported significant issues including React hook dependency warnings and restricted global usage in tests.

## Facts
- Command failed to change directory to apps/desktop (No such file or directory)
- ESLint identified 337 problems (32 errors, 305 warnings) and 595 problems after stash/check
- Warnings include react-hooks/exhaustive-deps and no-restricted-globals (unexpected use of 'document')
- TSC (TypeScript Compiler) exited with code 0
- Files targeted: src/app/chat/sidebar/index.tsx, src/app/shell/hooks/use-statusbar-items.tsx, src/app/chat/sidebar/projects/workspace-groups.ts, src/types/hermes.ts

## Concepts
- eslint --fix
- react-hooks/exhaustive-deps
- no-restricted-globals
- tsc --noEmit
- TypeScript

## Files
- `apps/desktop/src/app/chat/sidebar/index.tsx`
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `apps/desktop/src/app/chat/sidebar/projects/workspace-groups.ts`
- `src/types/hermes.ts`

_Importance: 5 · Confidence: 1_
