---
type: Search
title: Search App.tsx for status strip and pulse references
description: Grep in hermes-agent web frontend
resource: agentmemory://observation/obs_ms7cgmbw_065f31489fe6
tags: ["grep search", "SidebarStatusStrip", "animate-pulse", "search"]
timestamp: 2026-07-30T10:01:49.577713+00:00
source: agentmemory
session_id: 20260730_044312_76bb72
importance: 2
confidence: 1
---
# Summary

A grep of App.tsx located the SidebarStatusStrip usage and the pulse animation conditional, confirming where status display and running-state animation are wired in the main app component.

## Facts
- Line 66 imports SidebarStatusStrip and gatewayLine from @/components/SidebarStatusStrip
- Line 1047 renders SidebarStatusStrip with status prop
- Line 1156 applies animate-pulse class when isActionRunning and not spin

## Concepts
- grep search
- SidebarStatusStrip
- animate-pulse

## Files
- `/Users/davec/.hermes/hermes-agent/web/src/App.tsx`

_Importance: 2 · Confidence: 1_
