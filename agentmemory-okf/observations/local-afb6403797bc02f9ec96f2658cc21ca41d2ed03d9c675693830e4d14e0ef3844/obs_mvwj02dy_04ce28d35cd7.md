---
type: CommandRun
title: TypeScript type-check fails in appOverlays.tsx
description: npx tsc --noEmit reports TS2322 in ui-tui project
resource: agentmemory://observation/obs_mvwj02dy_04ce28d35cd7
tags: ["TypeScript", "type checking", "TS2322", "null safety", "tsc --noEmit", "commandrun"]
timestamp: 2026-10-31T14:58:15.952692+00:00
source: agentmemory
session_id: local-afb6403797bc02f9ec96f2658cc21ca41d2ed03d9c675693830e4d14e0ef3844
importance: 4
confidence: 1
---
# Summary

A full TypeScript no-emit check of the ui-tui package surfaced one type error in src/components/appOverlays.tsx at line 343, where a `string | null` value is assigned to a `string`-typed target. The fix likely requires a null guard, fallback default, or narrowing before assignment. Because output was piped through `head -20`, additional errors may exist beyond those shown.

## Facts
- Ran `npx tsc -p tsconfig.json --noEmit` in /Users/davec/.hermes/hermes-agent/ui-tui with a 420s timeout
- Error TS2322 at src/components/appOverlays.tsx(343,13): Type 'string | null' is not assignable to type 'string'
- Root cause: a possibly-null string value is being assigned where a non-nullable string is required
- Reported exit_code is 0 (pipe to head masks tsc's exit status); only the first error was captured due to head -20

## Concepts
- TypeScript
- type checking
- TS2322
- null safety
- tsc --noEmit

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/components/appOverlays.tsx`
- `/Users/davec/.hermes/hermes-agent/ui-tui/tsconfig.json`

_Importance: 4 · Confidence: 1_
