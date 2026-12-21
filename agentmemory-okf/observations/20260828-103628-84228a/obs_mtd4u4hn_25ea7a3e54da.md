---
type: FileRead
title: Read desktop sessions sidebar component implementation
description: Inspecting sidebar/index.tsx lines 1455-1574 to understand nav rendering and click behavior
resource: agentmemory://observation/obs_mtd4u4hn_25ea7a3e54da
tags: ["React TypeScript component", "shadcn/ui sidebar pattern", "web drag regions no-drag", "nav route matching", "profile switching state", "fileread"]
timestamp: 2026-08-28T15:54:42.103919+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 3
confidence: 1
---
# Summary

The read inspected the desktop chat sidebar's nav rendering logic and click handling. Key design points are that visibility is owned by the layout tree rather than the sidebar, contributed nav items activate by route, and new sessions reset the chat profile. The no-drag carve-out exists to preserve clicks near the titlebar drag strips.

## Facts
- File read: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx, offset 1455, limit 120 lines.
- Component renders a Sidebar with collapsible="none", data-tour="sessions-sidebar", opacity-100, and border classes flipped between border-l/border-r-0 and border-r/border-l-0 based on panesFlipped.
- SidebarContent uses gap-0 overflow-hidden bg-transparent px-2.5; the first SidebarGroup has padding-top of calc(var(--titlebar-height)+0.375rem).
- Nav items are built by mapping [...SIDEBAR_NAV, ...contributedNav]; active state is true when currentView matches skills, messaging, artifacts, or cron, or when a contributed item has a route equal to the current pathname.
- Non-interactive rows (no action and no route) get aria-disabled and no pointer styling; interactive rows are rendered as SidebarMenuButton.
- Clicking a new-session item sets $newChatProfile to null before calling onNavigate(item), so the new chat lands in the live gateway profile.
- SidebarMenuButton classes include [-webkit-app-region:no-drag] because the rows sit under titlebar drag regions; drag regions win hit-testing over pointer-events, which was observed to swallow clicks on top rows on Linux/WSLg.

## Concepts
- React TypeScript component
- shadcn/ui sidebar pattern
- web drag regions no-drag
- nav route matching
- profile switching state

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx`

_Importance: 3 · Confidence: 1_
