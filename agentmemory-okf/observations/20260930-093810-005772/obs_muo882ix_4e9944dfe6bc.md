---
type: Search
title: Search for "allProfiles" in desktop store TypeScript files
description: Matched layout state and storage-key definitions in layout.ts
resource: agentmemory://observation/obs_muo882ix_4e9944dfe6bc
tags: ["allProfiles", "sidebar grouping", "computed atom", "localStorage keys", "search"]
timestamp: 2026-09-30T14:54:41.862584+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 2
confidence: 1
---
# Summary

The search located allProfiles-related sidebar state in apps/desktop/src/store/layout.ts. It shows separate storage keys and computed atoms for flat versus all-profiles sidebar grouping and agent grouping.

## Facts
- Searched path /Users/davec/.hermes/hermes-agent/apps/desktop/src/store with file_glob *.ts, output_mode content, context 2, pattern "allProfiles".
- Reported total_count was 16; displayed matches were grouped in layout.ts.
- layout.ts defines SIDEBAR_ALL_PROFILES_GROUPING_STORAGE_KEY as 'hermes.desktop.sidebarGrouping.allProfiles'.
- layout.ts defines SIDEBAR_ALL_PROFILES_AGENTS_GROUPED_STORAGE_KEY as 'hermes.desktop.sidebarAgentsGrouped.allProfiles'.
- Nearby storage keys include SIDEBAR_SESSION_ORDER_MANUAL_STORAGE_KEY, SIDEBAR_GROUPING_STORAGE_KEY, SIDEBAR_SORT_KEY_STORAGE_KEY, and SIDEBAR_ROW_META_STORAGE_KEY.
- $sidebarAgentsGrouped is a computed ReadableAtom over $showAllProfiles, $sidebarFlatAgentsGrouped, and $sidebarAllProfilesAgentsGrouped.
- $sidebarGrouping is a computed ReadableAtom over $sidebarAgentsGrouped, $sidebarFlatGrouping, $sidebarAllProfilesGrouping, and $showAllProfiles.

## Concepts
- allProfiles
- sidebar grouping
- computed atom
- localStorage keys

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/layout.ts`

_Importance: 2 · Confidence: 1_
