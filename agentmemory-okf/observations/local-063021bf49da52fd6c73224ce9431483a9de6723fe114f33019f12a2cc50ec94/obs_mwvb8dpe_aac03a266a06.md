---
type: Search
title: Search for project tree patterns
description: Searching for 'projectTree' and 'SidebarProjectTree' in sidebar component
resource: agentmemory://observation/obs_mwvb8dpe_aac03a266a06
tags: ["state management", "React hooks", "project tree structure", "filtering logic", "search"]
timestamp: 2026-11-24T23:12:43.106180+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 4
confidence: 1
---
# Summary

The search identified the implementation details of the project tree within the sidebar component. This reveals how project state is managed via a store and how types and filtering logic are applied to the sidebar display.

## Facts
- Found 18 matches in /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx
- The file uses a 'useStore' hook with $projectTree and $projectTreeLoading
- 'SidebarProjectTree' is a defined type used in useMemo hooks
- 'projectTreeCwd' is a used function/variable
- Logic involves filtering projects via 'resolveLiveProjectFilter' and 'filterToSessionBearingProjects'

## Concepts
- state management
- React hooks
- project tree structure
- filtering logic

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx`

_Importance: 4 · Confidence: 1_
