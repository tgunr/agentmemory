---
type: file_edit
title: Refactor sidebar project sorting logic
description: Replacing depth-based sorting with recursive tree traversal
resource: agentmemory://observation/obs_mwvbfk9f_69794bf8a264
tags: ["tree traversal", "recursive hierarchy", "sorting algorithm", "TypeScript", "React component", "file_edit"]
timestamp: 2026-11-24T23:18:18.195729+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 5
confidence: 1
---
# Summary

The project sorting logic in the sidebar was refactored from a depth-based sorting approach to a recursive tree traversal approach. This ensures that child projects appear directly under their parents in the UI, providing a more intuitive hierarchical view. It also adds a safety mechanism to catch and append orphan nodes.

## Facts
- Replaced depthOf calculation with a recursive walk function
- Implemented a hierarchical tree structure where children follow parents immediately
- Added handling for orphan projects (projects whose parents are missing) by appending them to the end
- Maintained existing deduplication logic

## Concepts
- tree traversal
- recursive hierarchy
- sorting algorithm
- TypeScript
- React component

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx`

_Importance: 5 · Confidence: 1_
