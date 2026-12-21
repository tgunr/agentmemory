---
type: CommandRun
title: ProfileDropdown component extracted from git history
description: apps/desktop/src/app/chat/sidebar/profile-switcher.tsx lines 867-975 from commit 27c02f6326
resource: agentmemory://observation/obs_mvuhaewq_b3dd758607ef
tags: ["React component", "Dropdown menu", "Profile switching UI", "Fleet gateway", "TypeScript", "commandrun"]
timestamp: 2026-10-30T04:34:47.156844+00:00
source: agentmemory
session_id: 20261029_231630_f90a63
importance: 3
confidence: 1
---
# Summary

The terminal command extracted lines 867-975 of profile-switcher.tsx from git commit 27c02f6326, revealing the ProfileDropdown React component implementation. This component renders a compact profile switcher dropdown showing the active profile's tinted initial or placeholder, with create/import options, radio-group profile selection, and fleet gateway grouping for other connections. It uses i18n for localization and TypeScript with shadcn/ui dropdown primitives.

## Facts
- Git commit hash: 27c02f6326
- Component name: ProfileDropdown
- Uses shadcn/ui DropdownMenu primitives: DropdownMenu, DropdownMenuTrigger, DropdownMenuContent, DropdownMenuItem, DropdownMenuSeparator, DropdownMenuRadioGroup
- Renders active profile with ProfileGlyph and truncated label, falls back to placeholder title
- Includes "new profile" (add icon) and "import profile" (cloud-download icon) menu items
- Maps profiles array to ProfileDropdownItem radio options keyed by profile name
- Maps restGroups (FleetGroup[]) to FleetGatewayMenuGroup with ProfileLaunchContextMenu wrapper per agent
- Uses useI18n() for translations via t.profiles
- Props: activeKey, colors, connectionId, homeConnectionId, onCreate, onImport, onSelect, onSelectRest, profiles, restGroups

## Concepts
- React component
- Dropdown menu
- Profile switching UI
- Fleet gateway
- TypeScript

## Files
- `apps/desktop/src/app/chat/sidebar/profile-switcher.tsx`

_Importance: 3 · Confidence: 1_
