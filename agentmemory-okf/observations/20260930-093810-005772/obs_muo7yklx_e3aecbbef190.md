---
type: file_edit
title: Refactor orderedProfiles useMemo in session-context-rail.tsx
description: Default profile first, then user-ordered profiles using profileOrder
resource: agentmemory://observation/obs_muo7yklx_e3aecbbef190
tags: ["React useMemo dependency array", "profile ordering", "TypeScript refactoring", "file_edit"]
timestamp: 2026-09-30T14:47:18.738071+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 5
confidence: 1
---
# Summary

A patch edit refactored the orderedProfiles memo in session-context-rail.tsx to compute the default profile once, pass the user's profileOrder to sortByProfileOrder, and include profileOrder in dependencies, ensuring profile ordering stays consistent with the UI.

## Facts
- Modified /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/session-context-rail.tsx
- Extracted defaultProfile lookup into a variable, removing duplicate profileList.find calls and non-null assertion
- sortByProfileOrder now receives profileOrder instead of an empty array
- Added profileOrder to the useMemo dependency array
- Added explanatory comments about default profile ordering matching the profile switcher and rail

## Concepts
- React useMemo dependency array
- profile ordering
- TypeScript refactoring

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/session-context-rail.tsx`

_Importance: 5 · Confidence: 1_
