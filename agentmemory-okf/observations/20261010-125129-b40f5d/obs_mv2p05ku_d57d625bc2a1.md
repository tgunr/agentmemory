---
type: Search
title: Project name lookup in status bar components
description: grep for "project" in desktop shell status bar files
resource: agentmemory://observation/obs_mv2p05ku_d57d625bc2a1
tags: ["project tree store", "status bar items", "project name derivation", "cwd fallback", "React useMemo", "search"]
timestamp: 2026-10-10T17:53:12.507099+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 2
confidence: 1
---
# Summary

A grep of the desktop shell status bar files mapped how project names are derived for status items. The lookup relies on the project tree store with a cwd leaf fallback, relevant for understanding status bar behavior.

## Facts
- hooks/use-statusbar-items.tsx imports $projectTree and projectNameForCwd from '@/store/projects' (line 48)
- projectName is memoized with useMemo([currentCwd, projectTree]) via projectNameForCwd at line 285
- Status item label uses projectName, falling back to pathLeaf(currentCwd) when no named project (lines 563-566)
- Status item entry also carries projectName (line 666)
- statusbar-visibility.test.tsx returned no matches for "project"
- statusbar-controls.tsx is 361 lines; use-statusbar-items.tsx is 790 lines

## Concepts
- project tree store
- status bar items
- project name derivation
- cwd fallback
- React useMemo

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/statusbar-controls.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/statusbar-visibility.test.tsx`

_Importance: 2 · Confidence: 1_
