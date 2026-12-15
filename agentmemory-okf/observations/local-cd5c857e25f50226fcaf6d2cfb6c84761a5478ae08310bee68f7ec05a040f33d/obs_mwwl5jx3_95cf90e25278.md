---
type: FileRead
title: Inspect sidebar project ordering and data structures
description: Examining project tree hierarchy and sidebar interface definitions
resource: agentmemory://observation/obs_mwwl5jx3_95cf90e25278
tags: ["hierarchical tree traversal", "recursive walk algorithm", "synthetic UI elements", "SidebarProjectTree", "project ordering", "fileread"]
timestamp: 2026-11-25T20:38:13.527084+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 5
confidence: 1
---
# Summary

The user ran a multi-part command to inspect the implementation of project ordering and the sidebar's data models. This reveals how the hierarchical project tree is constructed and how orphans and "Home" projects are handled in the UI.

## Facts
- Projects are ordered using a hierarchical walk algorithm starting from root-level projects (parent_id is null).
- Orphaned projects (parents not in the tree) are appended to the end of the list.
- The system includes a synthetic "Home" project (isNoProject: true) for sessions without an assigned project.
- SidebarProjectTree includes metadata like connectionId and profile for projects existing on other gateways.
- Deduplication is performed during ordering to handle Windows path casing issues.

## Concepts
- hierarchical tree traversal
- recursive walk algorithm
- synthetic UI elements
- SidebarProjectTree
- project ordering

## Files
- `apps/desktop/src/app/chat/sidebar/index.tsx`
- `apps/desktop/src/app/chat/sidebar/projects/workspace-groups.ts`

_Importance: 5 · Confidence: 1_
