---
type: FileRead
title: Read chat sidebar component lines 1476-1497
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx
resource: agentmemory://observation/obs_mtd8f7df_9f585eb03c36
tags: ["React sidebar component", "ConnectionSwitcher", "navigation menu mapping", "fileread"]
timestamp: 2026-08-28T17:35:04.463967+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 3
confidence: 1
---
# Summary

Read a section of the chat sidebar component containing the gateway ConnectionSwitcher control and the start of the sidebar navigation menu rendering. The gateway switcher is a distinct bordered chip pinned above profile squares, with auto-hide behavior for single-gateway setups. Navigation active states are determined by matching item IDs against currentView for several known views.

## Facts
- File has 1937 total lines; read offset 1476, limit 22, showing lines 1476-1497
- Gateway switcher uses ConnectionSwitcher component in a bordered chip above profile rail, auto-hides when single gateway registered
- ConnectionSwitcher onConnect navigates to `${SETTINGS_ROUTE}?tab=connections`
- SidebarMenu maps combined SIDEBAR_NAV and contributedNav items
- Active view computed for item IDs: skills, messaging, artifacts, cron

## Concepts
- React sidebar component
- ConnectionSwitcher
- navigation menu mapping

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx`

_Importance: 3 · Confidence: 1_
