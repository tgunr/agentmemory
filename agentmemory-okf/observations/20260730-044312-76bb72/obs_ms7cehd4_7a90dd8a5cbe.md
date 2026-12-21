---
type: Search
title: Located footer/status bar references in App.tsx
description: Grep of /Users/davec/.hermes/hermes-agent/web/src/App.tsx for Footer and statusBar patterns
resource: agentmemory://observation/obs_ms7cehd4_7a90dd8a5cbe
tags: ["React component composition", "SidebarFooter component", "status prop passing", "grep search pattern", "search"]
timestamp: 2026-07-30T10:00:09.827495+00:00
source: agentmemory
session_id: 20260730_044312_76bb72
importance: 3
confidence: 1
---
# Summary

A grep search was run to find footer and status bar implementation details in the web frontend's App.tsx. The results show that the footer is rendered via a SidebarFooter component receiving a sidebarStatus prop, which is useful for tracing where app status is displayed in the UI.

## Facts
- Line 65: SidebarFooter imported from "@/components/SidebarFooter"
- Line 696: component receives status={sidebarStatus} prop
- Line 743: <SidebarFooter status={sidebarStatus} /> rendered in JSX
- No direct "footer" string or status bar component matched other than SidebarFooter usage

## Concepts
- React component composition
- SidebarFooter component
- status prop passing
- grep search pattern

## Files
- `/Users/davec/.hermes/hermes-agent/web/src/App.tsx`
- `/Users/davec/.hermes/hermes-agent/web/src/components/SidebarFooter.tsx`

_Importance: 3 · Confidence: 1_
