---
type: discovery
title: Search for status bar profile switcher components
description: Session search for gateway and profile switcher UI elements
resource: agentmemory://observation/obs_mun4384d_9c3edab36158
tags: ["gateway switcher", "status bar widget", "profile switcher", "fleet profile rail", "connection management", "discovery"]
timestamp: 2026-09-29T20:11:11.195708+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 5
confidence: 1
---
# Summary

Searched historical session data to identify the implementation details of the profile/gateway switcher. Found that the status bar widget was removed in favor of a sidebar-based switcher in recent dev builds, and identified the relevant React components for reconnection/gateway switching.

## Facts
- The component `profile-switcher.tsx` handles gateway switching.
- The component `use-statusbar-items.tsx` previously contained a status bar gateway widget that was removed.
- `connection-switcher.tsx` has an `iconOnly` prop and a "Gateway:" prefix span.
- The UX difference between 'pro.local' (stable) and 'mini.local' (dev) is due to the 'fleet profile rail' feature introduced in the dev build.

## Concepts
- gateway switcher
- status bar widget
- profile switcher
- fleet profile rail
- connection management

## Files
- `connection-switcher.tsx`
- `use-statusbar-items.tsx`
- `profile-switcher.tsx`

_Importance: 5 · Confidence: 1_
