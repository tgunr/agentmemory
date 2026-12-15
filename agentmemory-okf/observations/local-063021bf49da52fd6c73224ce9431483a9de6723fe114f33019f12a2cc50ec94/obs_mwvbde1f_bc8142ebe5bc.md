---
type: CommandRun
title: Grep projectModel in sidebar component
description: Searching for usages of projectModel in app/chat/sidebar/index.tsx
resource: agentmemory://observation/obs_mwvbde1f_bc8142ebe5bc
tags: ["React useMemo", "Sidebar project tree", "SidebarProjectTree", "commandrun"]
timestamp: 2026-11-24T23:16:36.819515+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 3
confidence: 1
---
# Summary

The user searched for occurrences of "projectModel" within the sidebar component to understand its role in the UI logic. The results show it manages the project tree structure and its state within the sidebar.

## Facts
- The term "projectModel" is used extensively in app/chat/sidebar/index.tsx
- projectModel is typed as SidebarProjectTree[]
- It is initialized using useMemo on line 989
- It is used to derive agentProjectTree, find specific projects, and check for project rows

## Concepts
- React useMemo
- Sidebar project tree
- SidebarProjectTree

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx`

_Importance: 3 · Confidence: 1_
