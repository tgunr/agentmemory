---
type: Search
title: Found profileRailVisible and SETTINGS_ROUTE usages in statusbar hook
description: Searched use-statusbar-items.tsx for profile rail visibility and settings route references
resource: agentmemory://observation/obs_muo7zu8f_cb8d85ce11f9
tags: ["React hooks", "useStore", "profile rail visibility", "status bar items", "search"]
timestamp: 2026-09-30T14:48:17.869294+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 5
confidence: 1
---
# Summary

A search across the status bar items hook found four matches for profileRailVisible and SETTINGS_ROUTE, showing how profile rail visibility state is imported, consumed via a store hook, and rendered, while SETTINGS_ROUTE is imported for route navigation. This establishes the hook's dependencies on profile rail preferences and route constants.

## Facts
- File searched: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx
- Line 44 imports $profileRailVisible from '@/store/profile-rail-prefs'
- Line 80 imports SETTINGS_ROUTE alongside CRON_ROUTE and WEBHOOKS_ROUTE from '../../routes'
- Line 126 reads profileRailVisible via useStore($profileRailVisible)
- Line 651 references profileRailVisible in component output

## Concepts
- React hooks
- useStore
- profile rail visibility
- status bar items

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 5 · Confidence: 1_
