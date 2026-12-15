---
type: file_edit
title: Implement hierarchical project sorting in sidebar
description: Updating sidebar component to support parent-child project relationships
resource: agentmemory://observation/obs_mwvbewqs_695d54903df0
tags: ["hierarchical sorting", "recursive depth calculation", "TypeScript", "React component", "file_edit"]
timestamp: 2026-11-24T23:17:47.716462+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 6
confidence: 1
---
# Summary

The sidebar project list was previously sorted linearly. This change introduces a hierarchical sorting mechanism so that child projects appear immediately after their parents, improving the visual structure of the UI.

## Facts
- Added a `depthOf` recursive function to calculate nesting level based on `parent_id`.
- Implemented hierarchical sorting that orders by depth, then by label for siblings.
- Modified the deduplication logic to use the new `hierarchical` array instead of the original `sorted` array.

## Concepts
- hierarchical sorting
- recursive depth calculation
- TypeScript
- React component

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx`

_Importance: 6 · Confidence: 1_
