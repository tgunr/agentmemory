---
type: FileRead
title: Gateway switcher: far-left pop-up relocation spec
description: references/gateway-switcher-far-left.md (hermes-desktop, commit 73bd9b7)
resource: agentmemory://observation/obs_mtdbac7n_afd67e69969b
tags: ["ConnectionSwitcher component", "far-left pop-up trigger", "sidebar rail sprawl", "Hermes desktop", "gateway switcher", "fileread"]
timestamp: 2026-08-28T18:55:16.305111+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 7
confidence: 1
---
# Summary

Read the design reference for moving the Hermes desktop gateway switcher from horizontal sidebar sprawl to a compact far-left icon-only pop-up trigger. The document specifies component changes, removal sites, mount location, build verification greps, and macOS dev-build shipping quirks where code-signing fails but the asar is already in place.

## Facts
- Component: ConnectionSwitcher at apps/desktop/src/app/chat/sidebar/connection-switcher.tsx, props compact/iconOnly/onConnect
- Visibility gate: returns null when connections.length <= 1; matters only with 2+ registered gateways
- Two render sites to modify: ProfileRail fleet sprawl in profile-switcher.tsx (change FleetRestGroup branch to null), and StatusbarGatewaySwitcher entry id 'gateway-switcher' in use-statusbar-items.tsx (delete entry)
- Far-left mount point: apps/desktop/src/app/chat/sidebar/index.tsx, top of session-sidebar SidebarGroup before chat-list group; render compact icon-only ConnectionSwitcher with auto-hide
- Build verification: grep dist/assets/index-*.js for present iconOnly/pb-1.5 pt-0.5 and absent profile-rail-rest-square, gateway-switcher
- Ship recipe on mini.local: npm run dist:mac fails at code-signing node-pty's pty.node but app.asar is already written to release/mac-arm64/Hermes.app/Contents/Resources/app.asar before failure
- /Applications/Hermes.app is same inode as release build; cp reports identical (expected), only need to restart app after force-quit by exact main PID

## Concepts
- ConnectionSwitcher component
- far-left pop-up trigger
- sidebar rail sprawl
- Hermes desktop
- gateway switcher

## Files
- `references/gateway-switcher-far-left.md`
- `apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`
- `apps/desktop/src/app/chat/sidebar/index.tsx`
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 7 · Confidence: 1_
