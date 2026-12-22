---
type: file_edit
title: Removed $profileRailVisible import from use-statusbar-items.tsx
description: Patch deleted import of $profileRailVisible from '@/store/profile-rail-prefs'
resource: agentmemory://observation/obs_muo7zxei_079622d095fa
tags: ["TypeScript import removal", "store import", "unresolved variable reference", "file_edit"]
timestamp: 2026-09-30T14:48:21.976133+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 5
confidence: 1
---
# Summary

A patch removed the import of $profileRailVisible from '@/store/profile-rail-prefs' in use-statusbar-items.tsx, but the variable is still referenced at line 125, introducing a TypeScript compilation error. Linting was skipped for .tsx files. The edit succeeded but left an unresolved symbol in the code.

## Facts
- File modified: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx
- Removed line: import { $profileRailVisible } from '@/store/profile-rail-prefs'
- TypeScript error at line 125 col 39: Cannot find name '$profileRailVisible'. Did you mean 'profileRailVisible'?
- Lint status: skipped (no linter for .tsx files)
- Warning: file was last read with partial view pagination

## Concepts
- TypeScript import removal
- store import
- unresolved variable reference

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 5 · Confidence: 1_
