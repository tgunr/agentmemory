---
type: file_edit
title: Add SidebarProjectTree import to use-statusbar-items
description: Updating hook dependencies in desktop shell
resource: agentmemory://observation/obs_mwvbcvqp_0c087f68e0c7
tags: ["TypeScript type imports", "React hooks", "status bar integration", "file_edit"]
timestamp: 2026-11-24T23:16:13.105778+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 5
confidence: 0.9
---
# Summary

The file use-statusbar-items.tsx was patched to include the SidebarProjectTree type import. This is likely necessary for type safety when interacting with workspace group data within the status bar hooks.

## Facts
- Added type import for SidebarProjectTree from @/app/chat/sidebar/projects/workspace-groups
- Modified /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx

## Concepts
- TypeScript type imports
- React hooks
- status bar integration

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 5 · Confidence: 0.9_
