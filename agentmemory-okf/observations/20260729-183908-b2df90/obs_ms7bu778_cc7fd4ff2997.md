---
type: FileRead
title: Read workspace-groups.ts implementation
description: Inspecting sidebar project tree logic
resource: agentmemory://observation/obs_ms7bu778_cc7fd4ff2997
tags: ["immutable tree updates", "sidebar project tree", "session filtering", "overlay logic", "fileread"]
timestamp: 2026-07-30T09:44:23.535405+00:00
source: agentmemory
session_id: 20260729_183908_b2df90
importance: 5
confidence: 1
---
# Summary

The user inspected the implementation of project session filtering and lane overlaying in the sidebar component. This code manages how project trees are updated when sessions are excluded or live lanes are overlaid.

## Facts
- The file contains logic for managing `SidebarProjectTree` structures.
- `excludeProjectSessions` filters sessions within groups and repos while maintaining immutability.
- `overlayLiveLanes` applies live session overlays across the project repository subtree.
- The implementation uses a `changed` flag to maintain reference stability for unchanged branches of the tree.

## Concepts
- immutable tree updates
- sidebar project tree
- session filtering
- overlay logic

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/workspace-groups.ts`

_Importance: 5 · Confidence: 1_
