---
type: FileRead
title: Read sidebar index.tsx (lines 1448-1538)
description: React sidebar component with pinned session reordering and nav menu
resource: agentmemory://observation/obs_mtd7ap32_0c3a13db3417
tags: ["React sidebar", "session pinning", "lineage-root ids", "titlebar drag region", "no-drag carve-out", "fileread"]
timestamp: 2026-08-28T17:03:34.523922+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 3
confidence: 1
---
# Summary

Read a slice of the desktop sidebar component covering pinned-session reorder logic and the top nav menu rendering. The pinned store uses durable lineage-root ids, so sortable ids are translated before persisting. Nav rows handle active highlighting per view and include a no-drag carve-out to remain clickable under the titlebar drag region.

## Facts
- reorderPinned translates sortable session ids to durable lineage-root ids via sessionByAnyId and sessionPinId before calling setPinnedSessionOrder
- Sidebar renders with collapsible="none", data-tour="sessions-sidebar", with custom border/background styling classes
- ConnectionSwitcher rendered iconOnly with onConnect navigating to SETTINGS_ROUTE connections tab
- SidebarMenu maps over SIDEBAR_NAV plus contributedNav; active state covers skills, messaging, artifacts, cron views and contributed routes
- SidebarMenuButton includes [-webkit-app-region:no-drag] carve-out because titlebar drag regions swallow clicks on top rows (Linux/WSLg)
- Content truncated mid-classNames at line ~1512

## Concepts
- React sidebar
- session pinning
- lineage-root ids
- titlebar drag region
- no-drag carve-out

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx`

_Importance: 3 · Confidence: 1_
