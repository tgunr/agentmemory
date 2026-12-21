---
type: file_edit
title: Patch status bar projects menu to use profileProjectTree
description: Updated two references in use-statusbar-items.tsx from projectTree to profileProjectTree
resource: agentmemory://observation/obs_mxaep8na_8373d9faa685
tags: ["React TypeScript TSX", "status bar items", "project hierarchy menu", "profileProjectTree", "file_edit"]
timestamp: 2026-12-05T12:46:21.190026+00:00
source: agentmemory
session_id: local-fb26e7290401df67aa3558aeea6e9355faf74ba95c487ef01d820b32cbb282c9
importance: 4
confidence: 1
---
# Summary

A patch updated the status bar projects menu so both its visibility condition and its hierarchy menu construction use profileProjectTree instead of projectTree. This keeps the menu consistent with the profile-derived project tree. The edit succeeded with no errors.

## Facts
- Edited /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx
- Changed hidden condition from projectTree.length === 0 to profileProjectTree.length === 0
- Changed buildProjectHierarchyMenuItems argument from projectTree to profileProjectTree
- Patch applied successfully; lint was skipped because no linter exists for .tsx files

## Concepts
- React TypeScript TSX
- status bar items
- project hierarchy menu
- profileProjectTree

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 4 · Confidence: 1_
