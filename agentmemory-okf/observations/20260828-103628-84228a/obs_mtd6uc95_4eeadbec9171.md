---
type: FileRead
title: Gateway switcher far-left pop-up reference
description: Reference doc for relocating the Hermes desktop gateway switcher to a compact far-left pop-up
resource: agentmemory://observation/obs_mtd6uc95_4eeadbec9171
tags: ["gateway switcher", "pop-up trigger", "fleet rail", "status bar", "build verification", "fileread"]
timestamp: 2026-08-28T16:50:51.398371+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 5
confidence: 1
---
# Summary

This reference explains why the gateway switcher should become a far-left compact pop-up trigger and where to change the desktop sidebar, profile rail, status bar, and build verification. It also documents the mini.local dev-build shipping quirk where the asar is already installed despite the final signing failure.

## Facts
- Documents the mini.local 0.17.0 issue: the fleet-rail gateway switcher caused horizontal sprawl after profiles.
- The desired UI is a compact icon-only pop-up trigger, not a permanent horizontal selector.
- ConnectionSwitcher lives at apps/desktop/src/app/chat/sidebar/connection-switcher.tsx and returns null when connections.length is 1 or less.
- Remove rail sprawl by changing the fleetSequence branch in profile-switcher.tsx to null instead of rendering FleetRestGroup.
- Remove the status-bar horizontal caret by deleting the gateway-switcher entry from use-statusbar-items.tsx.
- Mount the compact icon-only ConnectionSwitcher at the top of the session-sidebar SidebarGroup in apps/desktop/src/app/chat/sidebar/index.tsx.
- Verify the built bundle contains iconOnly and pb-1.5 pt-0.5, and lacks profile-rail-rest-square and gateway-switcher.
- On mini.local, npm run dist:mac fails code signing, but app.asar is already written; /Applications/Hermes.app shares the same inode, so only an app restart is needed.

## Concepts
- gateway switcher
- pop-up trigger
- fleet rail
- status bar
- build verification

## Files
- `references/gateway-switcher-far-left.md`
- `apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`
- `apps/desktop/src/app/chat/sidebar/profile-switcher.tsx`
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `apps/desktop/src/app/chat/sidebar/index.tsx`

_Importance: 5 · Confidence: 1_
