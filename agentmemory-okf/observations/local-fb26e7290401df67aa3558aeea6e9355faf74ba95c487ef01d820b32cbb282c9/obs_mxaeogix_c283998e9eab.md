---
type: Search
title: Located buildProjectHierarchyMenuItems in statusbar hook
description: Search for buildProjectHierarchyMenuItems across desktop src returned 2 matches in one file
resource: agentmemory://observation/obs_mxaeogix_c283998e9eab
tags: ["search_files", "project hierarchy menu", "statusbar items hook", "menu item construction", "React hook", "search"]
timestamp: 2026-12-05T12:45:44.745850+00:00
source: agentmemory
session_id: local-fb26e7290401df67aa3558aeea6e9355faf74ba95c487ef01d820b32cbb282c9
importance: 2
confidence: 1
---
# Summary

A code search for `buildProjectHierarchyMenuItems` in the desktop app's src directory located the helper's definition at line 140 of use-statusbar-items.tsx and its single call site at line 692, where its results are spread into a menu item list using projectTree, currentProjectId, and enterProject. This identifies the statusbar items hook as the sole owner of project hierarchy menu construction.

## Facts
- Search tool: search_files, path: /Users/davec/.hermes/hermes-agent/apps/desktop/src, pattern: buildProjectHierarchyMenuItems
- Total count: 2 matches, both in /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx
- Line 140: function declaration `function buildProjectHierarchyMenuItems(`
- Line 692: spread call `...buildProjectHierarchyMenuItems(projectTree, currentProjectId, enterProject)`
- Function signature takes projectTree, currentProjectId, and enterProject; called once
- Call succeeded (status ok, 130ms, no error)

## Concepts
- search_files
- project hierarchy menu
- statusbar items hook
- menu item construction
- React hook

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 2 · Confidence: 1_
