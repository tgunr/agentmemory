---
type: file_edit
title: Add project hierarchy menu builder
description: Implementing tree-based sorting and indentation for sidebar menu items
resource: agentmemory://observation/obs_mwvbbzyc_c66d6941f2bd
tags: ["tree traversal", "recursive depth calculation", "React components", "Codicon", "hierarchical sorting", "file_edit"]
timestamp: 2026-11-24T23:15:31.908578+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 5
confidence: 1
---
# Summary

The developer added a utility function to transform a flat project tree into a sorted, indented list of menu items. This allows the sidebar to correctly represent parent-child relationships in the UI.

## Facts
- Added `buildProjectHierarchyMenuItems` function to manage project tree display.
- The function implements recursive depth calculation for hierarchical sorting.
- Uses non-breaking spaces (&nbsp;) for visual indentation in the menu labels.
- Assigns Codicon icons based on project state (check for current, home for no-project, root-folder otherwise).

## Concepts
- tree traversal
- recursive depth calculation
- React components
- Codicon
- hierarchical sorting

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 5 · Confidence: 1_
