---
type: Search
title: Search for statusbar references
description: Searching codebase for 'statusbar' or 'StatusBar' patterns
resource: agentmemory://observation/obs_mxaemvdv_345a17fdeec6
tags: ["statusbar", "state management", "React hooks", "component architecture", "search"]
timestamp: 2026-12-05T12:44:30.691682+00:00
source: agentmemory
session_id: local-fb26e7290401df67aa3558aeea6e9355faf74ba95c487ef01d820b32cbb282c9
importance: 3
confidence: 1
---
# Summary

The agent performed a global search for statusbar-related terms to map out the component's architecture. It discovered several key files including hooks, stores, and tests, establishing the scope of the statusbar implementation.

## Facts
- Found 50 matches for "statusbar" or "StatusBar" in /Users/davec/.hermes/hermes-agent/apps/desktop/src
- Key files identified: @/store/statusbar-prefs, @/app/shell/hooks/use-statusbar-items, @/app/shell/statusbar-controls, and @/app/shell/context-menu/shell-menu-items.tsx
- The statusbar state is managed via stores/atoms like $statusbarHiddenIds
- UI elements use data-slot="statusbar" for styling and testing

## Concepts
- statusbar
- state management
- React hooks
- component architecture

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/statusbar-prefs.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/statusbar-controls.tsx`

_Importance: 3 · Confidence: 1_
