---
type: FileRead
title: Sidebar component read with temporary debug markers and gateway switcher prototype
description: Read lines 1476-1520 of sidebar/index.tsx (1949 total lines)
resource: agentmemory://observation/obs_mtd90tec_9818cb4c0215
tags: ["React sidebar component", "debug mount marker", "gateway switcher", "sidebar menu navigation", "fileread"]
timestamp: 2026-08-28T17:51:52.785935+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

Read a portion of the React sidebar component that contains temporary debug markers for a gateway switcher feature. The code includes a mount marker div, a test button, and the main sidebar menu rendering logic with active state detection for various navigation items. The debug markers indicate active development of a gateway selection UI that should sit above the profile rail.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx
- Lines 1476-1480 contain a TEMP DEBUG MOUNT MARKER div with "GW-MOUNT-HERE" text, styled with red border and yellow background
- Lines 1487-1493 contain a TEMP plain button test labeled "TEST-SWITCHER-BUTTON" with lime styling and console.log click handler
- Lines 1494-1500 show a nested placeholder div and a border-bottom divider element
- Lines 1501-1511 render SidebarMenu by mapping over SIDEBAR_NAV and contributedNav, with active state logic for skills, messaging, artifacts, cron, and route-based items
- Line 1513 checks isNewSession for item.id === 'new-session'
- File is 80875 bytes, not binary, not truncated content was truncated at line 1520

## Concepts
- React sidebar component
- debug mount marker
- gateway switcher
- sidebar menu navigation

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx`

_Importance: 5 · Confidence: 1_
