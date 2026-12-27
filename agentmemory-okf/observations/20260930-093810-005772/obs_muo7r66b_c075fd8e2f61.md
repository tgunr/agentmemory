---
type: FileRead
title: Read ProfileSwitcher dropdown component
description: profile-dropdown-switcher.tsx source inspected
resource: agentmemory://observation/obs_muo7r66b_c075fd8e2f61
tags: ["React dropdown component", "nanostores state management", "profile switcher UI", "file_read", "fileread"]
timestamp: 2026-09-30T14:41:33.439767+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 4
confidence: 1
---
# Summary

Read the ProfileSwitcher component source, which renders a dropdown profile picker beside the gateway switcher in the statusbar. It reads multiple nanostores for profile and connection state, manages a create-profile dialog triggered by an atom, and integrates fleet roster and local device switching. The read was truncated, so the full implementation is not captured.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-dropdown-switcher.tsx
- Exports React component ProfileSwitcher with optional compact prop
- Uses nanostores via useStore for $profiles, $profileOrder, $profileColors, $activeGatewayProfile, $showAllProfiles, $hasMultipleConnections, $connectionsRegistry, $activeConnectionId, $fleetRoster, $profileCreateRequest
- Handles profile creation dialog via $profileCreateRequest atom and useEffect ref comparison
- Imports UI primitives: DropdownMenu, Button, Codicon, ProfileGlyph, Loader2
- Imports local hooks: useLocalDeviceSwitch, useFleetRoster, useProfilePrewarm
- File content was truncated after line 95 during read

## Concepts
- React dropdown component
- nanostores state management
- profile switcher UI
- file_read

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-dropdown-switcher.tsx`

_Importance: 4 · Confidence: 1_
