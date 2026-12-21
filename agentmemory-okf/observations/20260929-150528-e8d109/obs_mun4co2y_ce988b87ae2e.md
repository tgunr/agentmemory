---
type: Search
title: Search for project-related keys in English i18n file
description: Found 6 matches across lines 2706-2708 and 3591-3593 in en.ts
resource: agentmemory://observation/obs_mun4co2y_ce988b87ae2e
tags: ["i18n translation keys", "localization strings", "English locale file", "search_files tool", "search"]
timestamp: 2026-09-29T20:18:31.783121+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 3
confidence: 1
---
# Summary

The search_files tool was invoked to locate project-related translation keys in the English i18n resource file. Six matches were found across two regions of en.ts: UI labels around line 2707-2708 and a nested projects filter object around line 3592-3593. This reveals how project terminology is localized in both the main navigation/menu area and session filtering interface.

## Facts
- Pattern searched: projects:|newProject|allProjects
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts
- Total count: 6 matches
- Line 2706: branches: 'Branches'
- Line 2707: projects: 'Projects' - UI label translation
- Line 2708: openFolder: 'Open folder as project…' - menu item
- Line 3591: noFilterMatches: 'No sessions match these filters'
- Line 3592: projects: { - nested object for project-related session filters
- Line 3593: showAllSessions: 'Show all sessions' - filter option

## Concepts
- i18n translation keys
- localization strings
- English locale file
- search_files tool

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 3 · Confidence: 1_
