---
type: Search
title: Sidebar nav and rail references in chat sidebar index.tsx
description: Search across the chat sidebar directory for sidebar nav/rail identifiers returned 23 matches in index.tsx
resource: agentmemory://observation/obs_mtd4trbx_a5fe7411905c
tags: ["sidebar navigation", "sidebar rail", "contribution registration", "profile grouping scope", "React useMemo", "search"]
timestamp: 2026-08-28T15:54:25.049972+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 3
confidence: 1
---
# Summary

A targeted search for sidebar navigation and rail symbols found 23 matches, all within the chat sidebar's index.tsx. The results reveal a built-in SIDEBAR_NAV list plus dynamically contributed nav items, with profile-based grouping gated on multiProfile. This indicates the sidebar supports extension contributions and complex profile/grouping state logic relevant to navigation UI work.

## Facts
- File /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx contains all 23 matches.
- Imports include MESSAGING_ROUTE, SIDEBAR_NAV_AREA, and type SidebarNavContribution at lines 140-142.
- SIDEBAR_NAV is defined as a SidebarNavItem[] constant beginning at line 189.
- At lines 328-332, navContributions is fetched via useContributions(SIDEBAR_NAV_AREA) and contributedNav is memoized with useMemo.
- Comments at lines 411-413 explain gating ALL-profiles grouping on multiProfile so a user dropping back to one profile is not stuck in a grouped view with the rail hidden.
- Comments at lines 483-485 describe filtering the nav pool against the __all__ sentinel while data still fans in when the persisted scope is ALL.
- Line 1474 renders a SidebarMenu with gap-px; line 1475 maps [...SIDEBAR_NAV, ...contributedNav]; line 1476 determines isInteractive from item.action or item.route.
- Comments at lines 1534-1536 note that labels truncate via min-w-0 when the rail is narrow, and the trailing chip's ml-auto provides pushing.

## Concepts
- sidebar navigation
- sidebar rail
- contribution registration
- profile grouping scope
- React useMemo

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx`

_Importance: 3 · Confidence: 1_
