---
type: Search
title: Search icon references in web/src/App.tsx
description: Grep found sidebar, resolver, and button icon usages
resource: agentmemory://observation/obs_ms7cc9ux_f0b8d1ad0bb2
tags: ["lucide-react icons", "sidebar navigation", "icon resolution", "React components", "search"]
timestamp: 2026-07-30T09:58:26.788101+00:00
source: agentmemory
session_id: 20260730_044312_76bb72
importance: 2
confidence: 1
---
# Summary

The grep exposed where App.tsx defines and renders icons across sidebar navigation, manifest resolution, and compact icon buttons. This helps locate the relevant code before editing icon-related UI behavior.

## Facts
- Command searched /Users/davec/.hermes/hermes-agent/web/src/App.tsx for "Icon|icon" and limited output to 30 lines
- Additional icon entries appear at lines 141 (Terminal), 190 (MessageSquare), 197 (BarChart3), 203 (Cpu), 221 (BookOpen), and 982 (RotateCw)
- Sidebar navigation entries map routes to lucide icons at lines 192-216, including /files FolderOpen, /logs FileText, /cron Clock, /skills Package, /plugins Puzzle, /mcp Plug, /channels Radio, /webhooks Webhook, /pairing ShieldCheck, /profiles Users, /config Settings, /env KeyRound, and /system Wrench
- resolveIcon is defined at line 251 and used for manifest icons at line 268
- Icon is destructured from item at line 847 and rendered at line 893
- size="icon" button usages occur at lines 541, 616, and 626; SidebarIconWithTooltip usages occur at lines 718 and 726

## Concepts
- lucide-react icons
- sidebar navigation
- icon resolution
- React components

## Files
- `/Users/davec/.hermes/hermes-agent/web/src/App.tsx`

_Importance: 2 · Confidence: 1_
