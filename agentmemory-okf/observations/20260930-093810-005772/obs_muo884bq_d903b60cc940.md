---
type: Search
title: Search for $showAllProfiles usages in store directory
description: Found 6 matches across 2 files
resource: agentmemory://observation/obs_muo884bq_d903b60cc940
tags: ["atom state management", "storedBoolean persistence", "profile toggle", "search"]
timestamp: 2026-09-30T14:54:44.195661+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 3
confidence: 1
---
# Summary

Searched the desktop store directory for $showAllProfiles assignments. The atom is defined in profile.ts using storedBoolean with a storage key, and also appears in connections.test.ts as a local test atom. This helps locate where the show-all-profiles toggle state is managed and persisted.

## Facts
- Defined in /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/profile.ts line 942 as atom<boolean>(storedBoolean(SHOW_ALL_PROFILES_STORAGE_KEY, false))
- Referenced in /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/connections.test.ts line 13 as atom(false)
- Total of 6 matches across 2 files

## Concepts
- atom state management
- storedBoolean persistence
- profile toggle

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/profile.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/connections.test.ts`

_Importance: 3 · Confidence: 1_
