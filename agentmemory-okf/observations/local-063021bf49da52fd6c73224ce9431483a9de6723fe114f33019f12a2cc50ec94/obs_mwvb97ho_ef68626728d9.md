---
type: Search
title: Search for projectModel in sidebar component
description: Searching for usages of projectModel within the chat sidebar
resource: agentmemory://observation/obs_mwvb97ho_ef68626728d9
tags: ["React useMemo", "SidebarProjectTree", "projectModel", "search"]
timestamp: 2026-11-24T23:13:21.708458+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 3
confidence: 1
---
# Summary

The search identified how projectModel is instantiated and utilized within the sidebar component. It is a memoized array of SidebarProjectTree objects used for tree navigation and project state management.

## Facts
- Found 7 matches for the pattern "projectModel" in /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx
- projectModel is a memoized value of type SidebarProjectTree[]
- projectModel is used to determine agentProjectTree, find specific projects, and check for project rows

## Concepts
- React useMemo
- SidebarProjectTree
- projectModel

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx`

_Importance: 3 · Confidence: 1_
