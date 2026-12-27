---
type: file_edit
title: Gateway switcher changed to icon-only globe trigger
description: Sidebar gateway control switched from labeled chip to centered globe button
resource: agentmemory://observation/obs_mtd99zje_c1d0a84aa65f
tags: ["icon-only control", "gateway switcher", "sidebar layout", "file_edit"]
timestamp: 2026-08-28T17:59:00.646718+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

The sidebar's gateway switcher was converted from a labeled control into an icon-only globe pop-up trigger. The ConnectionSwitcher component now receives an iconOnly flag, and its container is centered with reduced padding, keeping it visually distinct above the profile rail while avoiding horizontal sprawl.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx (around line 1474)
- ConnectionSwitcher now receives `iconOnly` prop
- Container changed to `flex justify-center ... py-0.5` (removed horizontal px-1 padding)
- Gateway switcher is pinned above the profile rail and auto-hides when only one gateway is registered

## Concepts
- icon-only control
- gateway switcher
- sidebar layout

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx`

_Importance: 5 · Confidence: 1_
