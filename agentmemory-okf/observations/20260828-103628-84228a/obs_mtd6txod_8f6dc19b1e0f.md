---
type: file_write
title: Wrote gateway switcher far-left pop-up design reference
description: skill_manage wrote references/gateway-switcher-far-left.md to hermes-desktop skill
resource: agentmemory://observation/obs_mtd6txod_8f6dc19b1e0f
tags: ["gateway switcher", "sidebar pop-up trigger", "ConnectionSwitcher component", "Hermes desktop UI layout", "file_write"]
timestamp: 2026-08-28T16:50:32.506057+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 5
confidence: 1
---
# Summary

A technical design reference was written documenting how to move the Hermes desktop gateway switcher from a horizontal sidebar-foot/status-bar layout to a far-left icon-only pop-up trigger on mini.local. The document specifies component changes, removal of two horizontal sprawl sites, the new mount point, bundle verification greps, and macOS build/dist quirks on mini.local.

## Facts
- File written: references/gateway-switcher-far-left.md in skill hermes-desktop
- Full path: /Users/davec/.hermes/skills/software-development/hermes-desktop/references/gateway-switcher-far-left.md
- Document covers relocating the gateway switcher on Hermes desktop mini.local (dev 0.17.0) from horizontal sidebar sprawl to a compact far-left icon-only pop-up trigger
- Component: ConnectionSwitcher at apps/desktop/src/app/chat/sidebar/connection-switcher.tsx with props compact, iconOnly, onConnect
- Removal targets: ProfileRail FleetRestGroup branch in profile-switcher.tsx and StatusbarGatewaySwitcher entry id 'gateway-switcher' in use-statusbar-items.tsx
- Mount point: top of session-sidebar SidebarGroup in apps/desktop/src/app/chat/sidebar/index.tsx
- Verification via grep on dist/assets/index-*.js: iconOnly present, profile-rail-rest-square and gateway-switcher absent
- Build note: npm run dist:mac fails at code-signing (node-pty pty.node) but app.asar is written before failure; mini.local installed app shares inode with release build

## Concepts
- gateway switcher
- sidebar pop-up trigger
- ConnectionSwitcher component
- Hermes desktop UI layout

## Files
- `/Users/davec/.hermes/skills/software-development/hermes-desktop/references/gateway-switcher-far-left.md`

_Importance: 5 · Confidence: 1_
