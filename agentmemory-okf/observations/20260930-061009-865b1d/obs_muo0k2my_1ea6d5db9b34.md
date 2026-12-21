---
type: FileRead
title: Read ProfileSwitcher component source
description: profile-dropdown-switcher.tsx in desktop chat sidebar
resource: agentmemory://observation/obs_muo0k2my_1ea6d5db9b34
tags: ["React nanostores integration", "shadcn/ui DropdownMenu", "profile switcher component", "fleet roster integration", "プロファイルスイッチャー", "fileread"]
timestamp: 2026-09-30T11:20:04.950978+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

Read the ProfileSwitcher component which renders a profile picker dropdown beside the gateway switcher in the statusbar. It reads profile state from nanostores, renders a shadcn/ui dropdown menu, and coordinates profile selection, creation, and fleet roster integration. The file was partially truncated during the read.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-dropdown-switcher.tsx
- Component: ProfileSwitcher({ compact = false }) exported at line 65
- Uses nanostores React integration (useStore) and React Router useNavigate
- Imports store atoms: $profiles, $profileOrder, $profileColors, $activeGatewayProfile, $showAllProfiles, $connectionsRegistry, $hasMultipleConnections, $activeConnectionId, $fleetRoster, $profileCreateRequest
- Imports from @/store/profile: selectProfile, refreshActiveProfile, setShowAllProfiles, sortByProfileOrder, normalizeProfileKey, profileLabel, ALL_PROFILES
- Uses shadcn/ui DropdownMenu components and custom FleetGatewayMenuGroup
- Integrates useLocalDeviceSwitch, useFleetRoster, useProfilePrewarm hooks
- Handles profile create request via $profileCreateRequest atom with useRef change detection
- Content truncated at line 96 of ~110 line limit

## Concepts
- React nanostores integration
- shadcn/ui DropdownMenu
- profile switcher component
- fleet roster integration
- プロファイルスイッチャー

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-dropdown-switcher.tsx`

_Importance: 5 · Confidence: 1_
