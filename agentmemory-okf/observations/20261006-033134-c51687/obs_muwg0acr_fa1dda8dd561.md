---
type: Search
title: Found sidebar project filter state in Hermes desktop app
description: Search for sidebarProjectFilter and hermes.desktop.sidebarProjectFilter returned 63 matches (truncated)
resource: agentmemory://observation/obs_muwg0acr_fa1dda8dd561
tags: ["persistent atom state management", "sidebar project filter", "desktop app state", "search"]
timestamp: 2026-10-06T08:54:45.096775+00:00
source: agentmemory
session_id: 20261006_033134_c51687
importance: 5
confidence: 1
---
# Summary

A search_files call located the sidebar project filter implementation across three files in the Hermes desktop app. The core state lives in store/layout.ts as a persistentAtom keyed by 'hermes.desktop.sidebarProjectFilter', with toggle and clear functions, and is consumed by the filter menu UI component. Results were truncated at 63 total matches.

## Facts
- SIDEBAR_PROJECT_FILTER_STORAGE_KEY = 'hermes.desktop.sidebarProjectFilter' defined at store/layout.ts line 62
- $sidebarProjectFilter is a persistentAtom initialized as [] with Codecs.stringArray at store/layout.ts lines 382-385
- toggleSidebarProjectFilter(projectId) toggles project in filter at store/layout.ts lines 816-818
- $sidebarFiltersActive computed atom combines project filter with status, profile, PR, and archived filters at lines 417-420
- clearSidebarFilters resets $sidebarProjectFilter to [] at store/layout.ts line 830
- filter-menu.tsx consumes $sidebarProjectFilter via useStore at lines 33 and 170
- index.tsx references $sidebarProjectFilter in sidebar imports at line 49 area

## Concepts
- persistent atom state management
- sidebar project filter
- desktop app state

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/layout.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/filter-menu.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx`

_Importance: 5 · Confidence: 1_
