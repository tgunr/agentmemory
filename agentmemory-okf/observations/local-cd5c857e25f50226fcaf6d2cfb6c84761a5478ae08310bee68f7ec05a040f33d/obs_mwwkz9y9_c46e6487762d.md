---
type: FileRead
title: Read sidebar sessions component
description: Inspecting implementation of project and group rendering in sidebar
resource: agentmemory://observation/obs_mwwkz9y9_c46e6487762d
tags: ["React conditional rendering", "drag-and-drop reordering", "sidebar component architecture", "workspace groups", "fileread"]
timestamp: 2026-11-25T20:33:20.673448+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 3
confidence: 1
---
# Summary

The user inspected a specific range of lines in the sessions-section.tsx file to understand how the sidebar handles project hierarchy, reordering, and workspace groups. This is part of investigating the sidebar's rendering logic.

## Facts
- File: apps/desktop/src/app/chat/sidebar/sessions-section.tsx
- Component implements conditional rendering for project content, empty states, and project overview lists.
- Supports drag-and-drop reordering via ReorderableList and SortableProjectOverviewRow.
- Handles 'Home' as a fixed fixture outside the sortable list.
- Renders SidebarWorkspaceGroup for workspace groups and GatewayProfileGroups for profile groups.

## Concepts
- React conditional rendering
- drag-and-drop reordering
- sidebar component architecture
- workspace groups

## Files
- `apps/desktop/src/app/chat/sidebar/sessions-section.tsx`

_Importance: 3 · Confidence: 1_
