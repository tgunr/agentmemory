---
type: Search
title: Found $profileRailVisible definition in profile-rail-prefs store
description: Searched for \$profileRailVisible in the desktop profile rail preferences file
resource: agentmemory://observation/obs_muo7w2sw_f151ee99a1dd
tags: ["Zustand persistentAtom", "modeBound store pattern", "desktop profile rail visibility toggle", "search"]
timestamp: 2026-09-30T14:45:22.349086+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 3
confidence: 1
---
# Summary

Search for \$profileRailVisible returned 12 matches, all located in profile-rail-prefs.ts. The file defines a persistent atom with key 'hermes.desktop.profileRailVisible' defaulting to true, exports a mode-bound writable store derived from it, and provides a toggleProfileRailVisible function to flip its boolean value.

## Facts
- Pattern searched: \$profileRailVisible
- File searched: /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/profile-rail-prefs.ts
- Total match count: 12
- Line 10: const \$profileRailVisiblePref = persistentAtom('hermes.desktop.profileRailVisible', true, Codecs.bool)
- Line 12-14: export const \$profileRailVisible = modeBound('profileRailVisible', \$profileRailVisiblePref, value => \$profileRailVisiblePref.set(value))
- Line 16-18: export function toggleProfileRailVisible() { \$profileRailVisible.set(!\$profileRailVisible.get()) }

## Concepts
- Zustand persistentAtom
- modeBound store pattern
- desktop profile rail visibility toggle

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/profile-rail-prefs.ts`

_Importance: 3 · Confidence: 1_
