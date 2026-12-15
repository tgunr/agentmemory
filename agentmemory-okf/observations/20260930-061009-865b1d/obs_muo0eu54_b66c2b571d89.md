---
type: discovery
title: Design documentation for gateway switcher relocation
description: Reviewing architectural changes for hermes-desktop
resource: agentmemory://observation/obs_muo0eu54_b66c2b571d89
tags: ["UI/UX Refactoring", "Component Architecture", "React Component Props", "Sidebar Navigation", "macOS Code Signing", "discovery"]
timestamp: 2026-09-30T11:16:00.660695+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 7
confidence: 1
---
# Summary

I read the design reference for relocating the gateway switcher in the Hermes desktop application. This document outlines the specific components to modify, the code to remove to prevent UI sprawl, and the new mounting location to match the 'pro' version's compact design.

## Facts
- The goal is to replace a horizontal sidebar gateway switcher with a compact far-left pop-up trigger.
- Current problematic component: `ConnectionSwitcher` in `apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`.
- The "horizontal sprawl" is caused by `FleetRestGroup` in `profile-switcher.tsx` and `StatusbarGatewaySwitcher` in `use-statusbar-items.tsx`.
- Target mount point: Top of session-sidebar in `apps/desktop/src/app/chat/sidebar/index.tsx`.
- The `ConnectionSwitcher` should only render if `connections.length > 1`.

## Concepts
- UI/UX Refactoring
- Component Architecture
- React Component Props
- Sidebar Navigation
- macOS Code Signing

## Files
- `references/gateway-switcher-far-left.md`
- `apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`
- `apps/desktop/src/app/chat/sidebar/index.tsx`
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 7 · Confidence: 1_
