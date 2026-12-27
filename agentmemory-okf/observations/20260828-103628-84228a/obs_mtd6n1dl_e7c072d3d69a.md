---
type: CommandRun
title: Located RestGroup rendering and rail mapping in profile-switcher.tsx
description: grep results in apps/desktop/src/app/chat/sidebar/profile-switcher.tsx
resource: agentmemory://observation/obs_mtd6n1dl_e7c072d3d69a
tags: ["fleet rail", "profile switcher", "RestGroup", "buildRestGroups", "FleetRestGroup", "profile rail mapping", "commandrun"]
timestamp: 2026-08-28T16:45:10.710667+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 5
confidence: 1
---
# Summary

A terminal grep command identified where RestGroup/FleetRestGroup is rendered and where the rail map emits active plus rest groups in profile-switcher.tsx. RestGroup comes from fleet-rail, is built via buildRestGroups, rendered as FleetRestGroup starting at line 500, and defined at line 946. ProfileRail (line 148) maps profiles and restGroups across multiple locations to render the rail UI.

## Facts
- RestGroup is imported from './fleet-rail' at line 99
- buildRestGroups is called at line 181 with activeConnectionId, connections, and roster
- FleetRestGroup component is rendered at line 500
- FleetRestGroup function is defined at line 946
- ProfileRail component starts at line 148
- restGroups are mapped at lines 195, 368, 471, 800, and 994
- profiles are mapped at lines 308, 329, 368, and 791

## Concepts
- fleet rail
- profile switcher
- RestGroup
- buildRestGroups
- FleetRestGroup
- profile rail mapping

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-switcher.tsx`

_Importance: 5 · Confidence: 1_
