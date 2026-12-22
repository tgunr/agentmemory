---
type: file_edit
title: Removed profileRailVisible declaration from use-statusbar-items hook
description: Patch removed useStore($profileRailVisible) line, leaving dangling reference
resource: agentmemory://observation/obs_muo802df_05a9a6d1b2fa
tags: ["Zustand useStore", "TypeScript undefined variable", "React hook cleanup", "file_edit"]
timestamp: 2026-09-30T14:48:28.416174+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 5
confidence: 1
---
# Summary

A patch deleted the `profileRailVisible` store subscription from the statusbar items hook, but a subsequent reference to `profileRailVisible` remains at line 649, causing a TypeScript "Cannot find name" error. The edit was applied successfully but leaves the file in a broken state requiring either removal of the remaining reference or restoration of the declaration.

## Facts
- File modified: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx
- Removed line: `const profileRailVisible = useStore($profileRailVisible)`
- TypeScript error [649:7]: Cannot find name 'profileRailVisible'. [2304]
- Lint status: skipped (no linter for .tsx files)
- Patch succeeded but introduced unresolved reference to profileRailVisible

## Concepts
- Zustand useStore
- TypeScript undefined variable
- React hook cleanup

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 5 · Confidence: 1_
