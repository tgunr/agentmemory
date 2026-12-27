---
type: FileRead
title: Read SessionContextRail component (lines 149-223)
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/session-context-rail.tsx
resource: agentmemory://observation/obs_muo81xcn_a06281e7546d
tags: ["React component", "TypeScript", "Store state management", "Profile management", "Connection management", "fileread"]
timestamp: 2026-09-30T14:49:55.220324+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 5
confidence: 1
---
# Summary

Read the middle portion of the SessionContextRail React component, which renders a session context rail UI. The component aggregates profile, connection, and project store state, computes display names and ordered profiles, and provides handlers for switching connections and profiles. Read was truncated; more content exists beyond line 223.

## Facts
- Component SessionContextRail exported at line 152
- Uses useI18n, multiple useStore hooks ($sessionContext, $profiles, $connectionsRegistry, $projectTree, etc.)
- Computes activeProfile via useMemo matching gatewayProfile against profileList
- Builds railLabel from sessionContextFields with role:value pairs
- Defines chooseConnection and chooseProfile handlers with triggerHaptic('selection')
- File is 417 lines total, 17093 bytes, read was truncated at line 223

## Concepts
- React component
- TypeScript
- Store state management
- Profile management
- Connection management

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/session-context-rail.tsx`

_Importance: 5 · Confidence: 1_
